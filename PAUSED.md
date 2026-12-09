# NHL 15: paused

Paused on 2026-12-09 to work on another game. This note says where things stand and where to pick
up. Details and evidence are in [devlog.md](devlog.md).

## Where it stands

- NHL 15 (CUSA00561, 1.00) boots on a **development build** of the CrossCrease runtime and plays
  its first-run match (Rangers vs Kings) at 60 fps; menus and pad control work. Sound, saves,
  other modes and a full match are not checked.
- The released runtime (0.4.16) still crashes at start: the fixes below are not released.
- Nothing NHL 15-specific is in the launcher beyond "early support" (install from .pkg).
- Online (Blaze 14.2.1.0.1-tabu.01, redirector), `crosscrease-server15`, website features and
  crash reporting: **not started**.

## Runtime work (nhl17 repository, branch `exec-load-address`)

All general emulation fixes, not NHL 15 hacks. Worktree used:
`nhl17-fix-devlost` next to the `nhl17` checkout.

1. **Fixed-address executables** (`e0b6619a`): `ET_SCE_EXEC` eboots load at their own address.
   On Windows the emulator must be started with bottom-up + high-entropy ASLR
   (`tools/run_nhl15.ps1` does this). The launcher does **not** do this yet.
2. **Guest TSC** (`cpu_patches.cpp`, `native_clock.*`): NHL 15 hardcodes the PS4 TSC rate
   (1,610,784,134 Hz) and reads `rdtsc` directly. The runtime now patches the game's `rdtsc`
   reads (125 in NHL 15) so they tick at the PS4 rate. Without it the game ran about 2.9x too fast.
3. **Pad queue**: `scePadRead` with several samples returned the oldest of 64 queued reports
   (about 250 ms late). It now returns the newest.
4. Developer aids: pad pipe sticks (`lx/ly/rx/ry`), `SHADPS4_LOG_TIME_CALLS=1` time probe.

**Not tested yet: NHL 17 on this branch.** Items 2 and 3 change shared code (clock, pad). Before
merging to `main`: run an NHL 17 offline match and an online match on this build, check speed,
input and that nothing regressed. Then merge, release, and NHL 15 can boot on a release runtime.

## Speed: settled, do not rescale again

Gameplay speed was checked hard and is **correct**:

- The sim thread paces itself at vaddr `0xee43a0` to a hardcoded 33,333,333 ns period
  (`0x1fca055`), so real consoles run 30 sim steps per second too. We measure 30.0.
- The intro game uses 5-minute periods (clock about 6x real time). The reference video
  (YouTube `6tFagtIon7A`, Xbox One) uses 2-minute periods (clock 15.3x). 15.3 / 6 = 5 / 2.
- Input: menus react in about 100 ms. Pausing during play takes about 0.5 s; that is the game
  waiting for its sim, not a queue in the runtime.
- The game still "feels" a bit slow to the owner. That is how a 30 Hz sim looks; it is not a
  timing bug.

## How to run and drive it

```powershell
powershell -File tools\run_nhl15.ps1 -FrameStats
powershell -File tools\control_nhl15.ps1 -Screenshot shot.png
powershell -File tools\control_nhl15.ps1 -Keys Cross
```

- Put a dev runtime build in `runtime-dev\shadPS4.exe` (ignored folder).
- Boot flow: language (Cross on English), PRESS Cross, EULA, welcome, Choose Side, match.
  Later boots go straight to the loading tips and the match. Read the screen before pressing:
  a wrong press starts the intro video or changes lines.
- Pass one key per `-Keys` call when calling from another `powershell -File` (a comma list
  arrives as one string).
- L2/R2 through the pad pipe do not work in menus (same as NHL 17), so the advanced game
  settings (L2 "Quick Settings" dropdown) cannot be opened by script.
- Start to match takes about 2 minutes.

## Next steps, in order

1. Test NHL 17 on the `exec-load-address` build; fix any regression; merge to `main`; release.
2. Launcher: start NHL 15 with the ASLR mitigation policy (start program, as in
   `tools/run_nhl15.ps1`), then a first NHL 15 release.
3. Online: Blaze 14 redirector and server (`crosscrease-server15`, private), notes in the blaze
   folder under `Games/NHL15/PS4/v1.00/Research`.
4. Website features and crash reporting, as for NHL 17.
