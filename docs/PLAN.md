# touchHLE core: plan and design log

Requested in chimera#177 (2026-10-01); feasibility evaluated and the project
started 2026-10-02. Upstream: touchHLE 0.3.0 (8eb3418), MPL-2.0, Rust, with
dynarmic (0BSD) for the ARM CPU.

## Why touchHLE fits a TAS core

- **One host thread.** Every app thread is a corosensei coroutine on the one
  thread touchHLE runs on, switched every 100,000 dynarmic ticks
  (`Environment::run`/`schedule_next_thread`). Scheduling is deterministic by
  construction; there is no thread pool to tame.
- **No fastmem.** dynarmic runs in page-table mode over a 4 GiB block of
  memory touchHLE owns, so no fault handler is involved. The Azahar core
  already runs dynarmic in the sandbox.
- **No firmware.** touchHLE IS the operating system (HLE). The five iPhone OS
  libraries apps link against are free software (`touchHLE_dylibs/README.md`),
  the fonts are Liberation and Noto. The core carries them all; a project is
  only the app.

## Decisions

### The picture: an OpenGL compiled into the core (2026-10-02)

touchHLE draws an app's OpenGL ES 1.1 through its GLES1-on-GL2 layer, which
needs a desktop OpenGL 2.1 COMPATIBILITY context: fixed function, matrix
stacks, client arrays. The GPU bridge's 760 entry points are core-profile
only (no glMatrixMode, glVertexPointer...), so the core draws with Mesa
softpipe behind OSMesa, built into it (`waterbox/setup-mesa.sh`, the release
and options pcsx2/flycast pin), whose legacy context is 3.3 compatibility.

The native reference uses a HOST build of the same Mesa (`setup-mesa.sh -n`),
never the host's own OpenGL: an app can query its OpenGL (glGetString,
glGetIntegerv, glReadPixels) and act on the answer, so the OpenGL is part of
the machine. A GPU path would mean adding ~100 fixed-function entry points to
the bridge and a compatibility context on the host; not planned.

### The clock: bought with instructions (2026-10-02)

The sandbox clock is frozen, and touchHLE reads the host clock in ~25 places
(scheduler sleeps, NSTimer, the EAGL frame limiter, NSDate, CFAbsoluteTime,
`time()`, `mach_absolute_time()`, audio units). Patch 0001 routes them all
through `crate::time` (`src/chimera/time.rs`), which keeps std's names:

- machine time = executed instructions at the CPU clock (412 MHz, the first
  iPhone's and the 3G's ARM11) + time skipped while every thread slept;
- when every thread is asleep the scheduler jumps the clock to the next
  deadline instead of sleeping;
- the date starts at the `rtc_start` setting (2010-01-01; not before 2001-01-01, Apple's epoch, which touchHLE assumes is past - three of the user's four games stopped on a date in 2000) and moves with it.

Upstream's own build keeps std's clocks (`crate::time` re-exports them).

### Frames: touchHLE's main loop in a coroutine (2026-10-02)

`Environment::run` never returns. The core runs touchHLE's `main` inside a
corosensei coroutine of its own (`src/chimera/mod.rs`) that yields at the end
of every frame. A frame is 1/60 s of machine time and ends:

- between two threads' turns, once the clock has passed the frame's end
  (`frame_boundary`, called where `run` polls the window); or
- when every thread is asleep past the frame's end: the clock moves to the end
  exactly, not past it (`idle_until`).

The next frame's input is polled the moment the machine resumes. Where a frame
ends depends only on the machine, never on the host.

### No SDL (2026-10-02)

`sdl2` is optional behind a new `sdl` feature; the `chimera` feature swaps
`window.rs` for `src/chimera/window.rs`, which keeps its public shape:

- the screen is a memory buffer OSMesa draws into; `swap_window` copies the
  picture out (BGRA, top row first) for the frontend;
- input is levels set once per frame (`set_touch`, `set_tilt`);
  `poll_for_events` turns the change into touch events ONE FINGER PER EVENT,
  in finger order - upstream's events carry a HashMap, whose iteration order
  is seeded per process;
- locale (en/US), battery (full), URL opening (refused) and message boxes
  (stderr) are fixed answers: they are part of the machine;
- resources (dylibs, fonts, default options) are built into the core
  (`src/chimera/resources.rs`), served through upstream's `ResourceFile`;
- touchHLE's log file is not written; its output goes to stderr only.

### Input (2026-10-02)

- `Touch 1`, `Touch 2`: a finger on the screen (buttons).
- `Touch 1 X/Y`, `Touch 2 X/Y`: where, 0..65535 across and down the picture as
  shown, neutral 32768, as every absolute position in Chimera is. The core
  converts with the live picture size (`pixel = axis * size / 65536`), so a
  rotated app is touched where it is seen.
- `Tilt X`, `Tilt Y`: -32768..32767, what an analog stick does in upstream's
  accelerometer simulation (and its tilt range/offset options still apply).

## Milestones

- [x] M0 native: stock touchHLE builds; TestApp built from upstream's source
  (`waterbox/build-testapp.py`, clang + touchHLE's common-3.0 SDK) passes its
  105 CLI tests on stock touchHLE.
- [x] M1 native reference: the `chimera` feature builds; TestApp's UIKit
  screen draws through the host Mesa; machine time is exactly 1 s per 60
  frames; two runs are byte-identical; a tap navigates.
- [x] M2 guest build (`waterbox/build-guest.sh`): cargo -Z build-std for
  `guest/waterbox-guest.json` (Ruffle's target: no red zone, no native TLS),
  the cc/cmake crates handed the guest kit's compilers through their
  `CC_waterbox_guest`/`CMAKE_TOOLCHAIN_FILE_waterbox_guest` variables, thread
  locals defined away; linked with the guest Mesa and the C++ kit's libstdc++
  and libgcc_eh. check-wbx clean. `waterbox/run-wbx.c` runs it as the engine
  does and prints run-native's lines. TestApp: native and sandbox digests
  identical over 300 frames; a tap, a savestate round trip before every frame
  (85 MB a state) and a state moved to a fresh host all end on the same
  picture; the CLI suite passes 105/105 in both, output identical.
- [x] M3 filesystem (patch 0003): Documents, Library/{Preferences,Caches} and
  tmp exist only in memory (`FileLocation::Memory`), directories list in name
  order (a BTreeMap in this build). Save-data export/import is still to do.
- [x] M4 sound (patch 0005): every device touchHLE opens - the app's own
  alcOpenDevice and touchHLE's for AudioQueue and system sounds - is an
  OpenAL Soft loopback device; at the end of each frame the core renders 735
  stereo pairs (44.1 kHz / 60) from each and mixes them. OpenAL Soft's output
  backends are not built at all (its null backend mixes on a thread that
  sleeps on the host clock), only its SSE2 mixer is (patch 0002). Its event
  thread still starts per context: miniBox runs it as a green thread that
  only wakes when a context is torn down. `waterbox/tests/apps/SoundTest` (our
  own app: silence for 1 s, one OpenAL tone, then two) sounds the same in
  both flavors, through a savestate before every frame and a state moved to
  a fresh host (hash of every frame's sound identical).
- [x] M5 savestates: rerecord and session legs in the gate (TestApp tap,
  SoundTest, SaveTest); a game leg runs session on every .ipa in
  tests/roms-local.
- [x] M6 package and gate (2026-10-02):
  - `waterbox.config` (system id `iOS`, controller "iPhone": Touch 1/2 +
    X/Y, Tilt X/Y; settings device_family, orientation, rtc_start, cpu_mhz),
    `file_slots.json` (game .ipa, savedata .zip), keybinds, licences;
    `build-package.sh` builds Mesa and the core itself, strips the packaged
    core's debug sections (248 MB -> 23 MB package; symbols kept).
  - Save data (patch 0006): the savedata slot's zip seeds Documents/Library
    in memory before the app starts; Export Save Data lists every file under
    Documents and Library (not Library/Caches), read between frames.
  - Memory domain "App Memory" (patch 0007): the app's whole 4 GiB address
    space, made in Init so it can be published before the machine starts.
  - Chimera's contract tests pass 8/8 against the package; they caught an
    rtc_start maximum that overflowed Int32.
  - `run-gate.sh`: 19 legs on TestApp, SoundTest, SaveTest and ClockTest
    (our own apps), plus the engine (chimera-run plays a tap movie on the
    package and lands on run-wbx's picture byte for byte). ~4 minutes.
    Negative controls seen red: a tap that is not seen (wrong field caught
    in the leg itself), cpu_mhz 600 vs 412 against the stall leg, and a
    sandbox core built at 413 MHz turned the clock and CLI legs red while
    the idle-bound legs stayed green - which is why ClockTest exists.
- [ ] M7 games from the user (2026-10-02: four decrypted .ipa files in
  Documents\TAS\roms\iOS, copied to tests/roms-local; the gate's game legs
  are waterbox/tests/game-list.txt):
  - **Terminator Salvation 1.0.7** (Gameloft): title -> menus -> NORMAL ->
    the 3D intro cutscene, scripted in the gate; native == sandbox.
  - **Tony Hawk's Pro Skater 2 1.2.1**: menus -> career -> The Hangar,
    skating; native == sandbox.
  - **Castle of Magic 1.0.4**: shows Gameloft's "may have been illegally
    downloaded" notice - this dump trips it (stock touchHLE shows the same;
    the appdb reports 1.0.4 working from other dumps). Needs a clean dump.
    It showed a bug of ours on the way (below).
  - **Low Grav Racer 2 1.1**: not in touchHLE's database; stops on
    +[NSBundle bundleWithPath:] for NGPlatformResources.bundle, then
    +[NSObject load], then NSOperationQueue (ngmoco's NGPlatform) - upstream
    touchHLE gaps, not this core's. SKIP in the gate.

### Found with the games (2026-10-02)

- **rtc_start before 2001** stopped three of the four at their first NSDate:
  touchHLE subtracts Apple's epoch (2001-01-01) and unwraps. Default now
  2010-01-01, minimum 2001-01-01.
- **A device turned at run time drew sheared rows** (Castle of Magic):
  OSMesa learns a buffer's size only at MakeCurrent, which touchHLE skips for
  a current context, so the context kept drawing 320-pixel rows that were
  read as 480. rotate_device now binds the current context again (patch
  0001).
- **Speed: miniBox's mmap**, not the core. The sandbox ran TestApp at 25 fps
  and the games at 8-11 fps against ~40 native; a CPU-only app (ClockTest)
  showed it was all at startup: 37.7 s in the first frame of THPS2. Every
  small mmap walked the whole 6 GiB arena page by page past the app's 4 GiB
  block, and softpipe alone makes 771 of them per GL context. miniBox
  569fe39 (chimera-common-minibox, local branch fast-mmap-placement) keeps a
  free count per 512-page group and steps over whole groups - same answers
  (20,928 syscalls of a THPS2 run identical old vs new, and a 20,000-step
  unit test against the old walk). Now: THPS2 first frame 0.87 s, games
  34-37 fps in the sandbox. The touchHLE core needs a Chimera built with it.

### Windows: every coroutine on a declared stack (2026-10-02)

The package passed every Linux leg and died on Windows in its first frame,
0xC0000005 in the guest's malloc, with nothing in minibox-diag.log. A ring of
every exception the handler saw (a file-backed view, so it outlives the
process) showed 215 faults all served, and the fatal one never reaching it:
Windows could not deliver it at all.

The stack pointer was on one of corosensei's stacks. corosensei reserves a
stack PROT_NONE and then makes it writable, so to miniBox it is ordinary
memory, and a clean page of that is write-protected until its first write
(dirty tracking). Windows pushes an exception onto the faulting thread's own
stack; with the stack pointer on such a page the push fails too, and the
process dies before any handler runs. Linux runs its handler on a
sigaltstack, so it never shows. miniBox says it in mb_page_native_prot: a
guest must say where its stacks are, with MAP_STACK (ares met the same).

Patch 0009: `chimera::GuestStack` maps writable with MAP_STACK and makes its
guard page after, and every coroutine runs on one - the machine's and
touchHLE's own threads (`environment::CoroutineStack`, part of the
`HostContext` type, so a thread made another way does not compile). Proven
on the 1060: same miniBox DLL, the package before dies at boot, after it the
tap movie and Terminator's 2700 frames give Linux's pictures byte for byte,
and a savestate every frame changes nothing. 2700 frames: 89 s on Windows,
81 s on Linux (Windows reads stack pages instead of watching them).

### An app that exits (2026-10-02)

Upstream ends the process when an app calls `exit()` or UIKit terminates it;
in a sandbox that is the guest dying. Patch 0004 instead stops the machine
where it stands (`chimera::exit_machine`): the core reports it is not running
and keeps the last picture.

### The patch series

Patches are written with `waterbox/make-patch.py`, never with a bare
`git diff`: the baseline is HEAD plus the patches before, so a file two
patches touch does not end up in both. `--amend NNNN` rewrites a patch from
the tree (its files only).

### A sideways app is shown sideways (user-decided, 2026-11-29, chimera#683)

A user reported that Angry Birds 1.0 is shown squeezed in Chimera, and that
the Starting Orientation setting (app, portrait, upside-down,
landscape-left, landscape-right) changes nothing, while touchHLE on its own
shows the app sideways and right. The owner decided on 2026-11-29:
investigate and fix.

What was found:

- **The picture was right; the shape Chimera showed it at was not.** The
  core draws a sideways app as touchHLE does: the screen OSMesa draws into
  is 480x320 for a landscape orientation, the app's picture is turned into
  it by touchHLE's own rotation matrix, and the core reports 480x320 every
  frame. Upstream's window does the same: it opens a 480x320 window for a
  landscape orientation. But the package declares a virtual size of
  320x480, and Chimera shows every picture at the package's virtual size
  when the core gives no display aspect of its own
  (`ce_session_virtual_width` and `SessionViewModel::shownSize`). So a
  480x320 picture was shown in an upright 320x480 frame, squeezed.
- **Why the setting seemed to change nothing.** The setting does reach
  touchHLE (`--landscape-left` and the others, applied after touchHLE's own
  per-app options, as upstream's command line is), but every orientation
  was shown in the same squeezed frame. And for an app that asks for a
  sideways screen in its Info.plist (UIInterfaceOrientation, as Tony Hawk's
  Pro Skater 2 does), "app", "portrait" and the app's own side give the
  same picture: touchHLE has no option that forces portrait, and with none
  it follows the app (upstream's `Environment::new`). An app that turns
  itself at run time with setStatusBarOrientation (Castle of Magic) also
  overrides the starting orientation. That is upstream's behaviour, kept.
- **The fix**: the core exports `GetDisplayAspectX`/`GetDisplayAspectY`,
  the picture's own width and height, so Chimera shows every picture in its
  own shape, square pixels. The declared virtual size stays for the time
  before the first picture. Nothing in the machine changes: the pictures,
  the sound and the touches are what they were; only the shape the window
  gives the picture changes. A touch is a fraction of the picture as shown
  (`transform_input_coords`), so with the picture shown in its true shape a
  touch lands where it is seen, as before for an upright app.

What the runs showed, natively, 900 frames each, before the fix (the
pictures are the same after it):

| app | app | portrait | upside-down | landscape-left | landscape-right |
| --- | --- | --- | --- | --- | --- |
| Tony Hawk's Pro Skater 2 (asks for landscape-right in Info.plist) | 480x320 | the same picture as app | 320x480, the app drawn on its side | the same picture as app | 480x320, upside down |
| Terminator Salvation (turns itself) | 480x320 | same | same | same | same |
| Castle of Magic (turns itself at its first frame) | 480x320 | same | same | same | same |

So the setting reaches touchHLE and does what upstream's options do: it
changes the picture only where the app does not decide for itself. Angry
Birds 1.0 is not among the apps here and was not run; from the report
(touchHLE alone shows it in a 480x320 window, Chimera shows it upright and
squeezed for every orientation) it is the first case.

Tested:

- New gate leg "the engine: a sideways app is shown sideways": TestApp at
  landscape-left draws 480x320 (native == sandbox, so the setting reaches
  touchHLE), and chimera-run reports the display aspect 480:320 for it, and
  320:480 at the default. Broken on purpose (the exports answering 320 and
  480 whatever the picture), it failed: Chimera was told 320:480 for the 480x320 picture (the gate without the games: 19 passed, 1 failed, 1 skipped; restored: 20 passed, 0 failed, 1 skipped).
- The machine did not change: 17 native runs of 900 frames (Tony Hawk's Pro
  Skater 2, Terminator Salvation and Castle of Magic at each of the five
  orientations, TestApp at two) print, before and after the fix, the same
  digests of the picture, its size, the clock and the sound. chimera-run on
  Tony Hawk's Pro Skater 2 reports aspect 480:320 after the fix; before it,
  the core gave no aspect, and Chimera used the 320x480 virtual size.
- Touches: unchanged in the machine. A touch is a fraction of the picture
  (`Touch 1 X/Y`), turned into the app's coordinates by
  `transform_input_coords`; the gate's Tony Hawk's Pro Skater 2 leg taps
  ACCEPT at the bottom right of its 480x320 menu five times and reaches The
  Hangar, natively and in the sandbox. What changes is only the window: it
  now shows the picture in the shape the fractions are of, so a click lands
  where it is seen.
- The gate with the four apps here (Low Grav Racer 2 is a SKIP, as before:
  it does not run in touchHLE 0.3.0): 29 passed, 0 failed, 1 skipped
  (before the change: 28, 0, 1). Chimera's contract tests passed.

Not tested: Angry Birds 1.0 (not here), and Chimera's window by hand: that
the window draws a picture at the display aspect a core reports is
Chimera's (`SessionViewModel::shownSize`), and FreeJ2ME-Plus has relied on
it since 2026-10-17.

Found on the way, not changed: the gate's "the screen moves" and "the run
goes where it should" count distinct values of the digest line's fourth
field, which is the clock (`time_ns=`), not the picture (`video=`, the
fifth), so they count different times, not different pictures.

## 2026-12-11 - Chimera's turbo states check

Chimera's Turbo seek runs frames without drawing them
(`SetRenderingEnabled(0)`) and stores states on the way; each must be the
same bytes as a state stored after the same frames drawn (the owner decided
on 2026-12-10 that every core's test script checks this). This core has no
`SetRenderingEnabled`: it draws every frame, so it passes as it is. The
test script's engine leg now runs the check on the tap movie's project
(`chimera-run --check-turbo-states 120,180,240`). The check runs with the
core's own Mesa (software), as CI does.

## Open questions

- Rust's HashMap seeds come from getrandom: a fixed stream in the sandbox,
  fresh randomness natively. Any HashMap order that reaches the app would
  make native and sandbox differ (the gate would show it). Touch events and
  directory listings are already ordered.
- OpenAL Soft runs a mixer thread with a real backend; the loopback device
  should avoid it. Check its event thread.
- Rust panics: the Ruffle core builds the guest `panic = "abort"`; touchHLE's
  `catch_unwind` paths are only for crash reports, so the same should do.
