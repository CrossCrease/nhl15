# CrossCrease NHL 15 devlog

Runtime and emulation work on NHL 15 (PS4, CUSA00561, 1.00). Online research (Blaze, servers,
modes) is kept out of this public repository: it is in the CrossCrease `blaze` notes
(`Blaze14.2.1.0.1-tabu.01/Games/NHL15/PS4/v1.00/Research/`) and in the private
`crosscrease-server15`.

## 2026-12-09

### Install

- Installed through the CrossCrease launcher 0.15.1 pre-release from the owner's .pkg into
  `G:\CrossCrease NVMe\nhl15\CUSA00561`: base game only, APP_VER 01.00, Europe
  (`EP0006-CUSA00561_00-NHLICEHOCKEY2015`). `sce_module` holds the game's own `libc.prx` and
  `libSceFios2.prx` (NHL 17 ships the same two).
- `eboot.bin` is a fake-signed SELF (SHA-256 `37df821aa288535d19f6d97a943cf7f3e7b1761500a19877a34e28c775269917`).
  `tools/self2elf.py` unpacks it to an ELF for disassembly (SHA-256 `edaefdd363a01aecbd81b8f16a942ef93bb745fc2a71bba9f0de087ebd6b1c63`;
  kept in ignored `artifacts/elf/`). Segments: RX vaddr 0x400000 size 0x36b2e8c, RW 0x3ab4000
  memsz 0x92d250. Live address = eboot base + vaddr.

### First boot on the NHL 17 runtime 0.4.16

- Runtime: the `runtime\` folder of the CrossCrease NHL 17 runtime package 0.4.16 (emulator
  `0.21.0 v0.4.15-4-g42c63890`), copied to ignored `runtime\`. Plain start, offline:
  `shadPS4.exe -g <game>\eboot.bin`, working directory `data\` with the runtime's default
  `config.json`/`users.json` (1280x720 window) and the player home folders created in advance.
- The game loads its scripts, configuration and shaders (missing optional files such as
  `settings.cfg` and `ctloverride.xml` are normal), initialises pad, user service and SSL, then
  crashes about 30 s in, every run at the same place: access violation in `strcmp`
  (vaddr 0x181aeb0, statically linked) on a "General Job Thread", `rdi` = NULL.
- Not the cause, checked: relocation. NHL 15 has 423 R_X86_64_RELATIVE relocations into its
  executable segment (vaddr 0x2fffc60..0x3003cc0, a const table that includes the HumanIK
  property definitions). Live memory shows them applied correctly (slot 0x30008c8 = base +
  0x32e778c, "PullIterationCount").
- Caller (lldb attached to the running game, return 0x144928e): a lookup loop at vaddr
  0x1449270 compares each name of a 0x20-byte-per-entry table with the parameter name being
  parsed (`PullIterationCount`, a HumanIK rig solver property; the name comes from animation
  data through 0x1855f20/0x18560c0). The table is in .bss at vaddr 0x42fd670 with 168 entries
  (count at `[rbp-0x208]`). Entries 0-7 have names (the first is "LeftFootFloorNormal", ids
  0xd4..0xda); from entry 8 on every entry has an id (0x37, 0x38, ...), a type and a default
  pointer but a NULL name. So the table that should name the HumanIK solver properties was
  built without their names. Call chain (return addresses, vaddr): 0x144928e < 0x140d718 <
  0x140d2d4 < 0x185c5dd < 0x8ce774 < 0x1a90a2a < 0x1a8f7bb < 0x1a92f61 < 0x182a65a.
- Next: find the code that fills the table at 0x42fd670 (it is reached through a registry at
  0x42fd600) and why it leaves the names empty under the emulator. NHL 17 runs this engine code
  on the same runtime, so compare with NHL 17's version of the same function.

### Root cause and fix: fixed-address executable

- Correction to the table reading above: the table starts at 0x42fd660 (entry layout: +0 type,
  +4 size, +8 type descriptor, +0x10 name, +0x18 kind, +0x1c id); entries 0-10 are named, from
  entry 11 (id 0x37) the names are NULL. A watchpoint showed the filler at vaddr 0x1463c90: for
  each HumanIK property id it calls 0x247e800 (type) and 0x247e730 (name).
- 0x247e730 reads `[0x2fffcf0 + id*4]` and the property array from 0x24c9a50, which is
  `mov eax, 0x30008a0`: absolute addresses, no relocation. NHL 15's eboot is `ET_SCE_EXEC`
  (e_type 0xfe00, entry 0x401490): a fixed-address executable linked to run at 0x400000.
  NHL 17's is `ET_SCE_DYNEXEC` (0xfe10, relocatable). The emulator mapped both at load base +
  vaddr (NHL 15 ended up at 0x57a0000 + 0x400000), so every absolute address in NHL 15's code
  pointed at unrelated memory; the HumanIK names were the first visible failure.
- Emulator fix (nhl17 branch `exec-load-address`, e0b6619a, general, not NHL 15-specific): map an
  `ET_SCE_EXEC` image at its lowest segment address with base 0.
- Windows: the low addresses are normally taken by the emulator process itself (main-thread
  stack at 0x400000-0x600000, heaps and DLL data up to about 0x5900000), so the fixed map failed
  (host crash in the loader). Launching the emulator with the process mitigation policy
  "bottom-up ASLR always on + high entropy" (PROC_THREAD_ATTRIBUTE_MITIGATION_POLICY,
  0x10000 | 0x100000) moves those allocations away; the eboot then loads at 0x400000. The
  NHL 15 start program has to launch the emulator this way (test launcher so far: a small C#
  CreateProcess wrapper).
- Result: NHL 15 runs past the old crash, shows its loading screens (skill stick control tips)
  and starts its first-run match (Rangers vs Kings): rink, players, crowd, HUD and the pause menu
  render (1st period 15:51, paused because the window had no focus). About 4 minutes from start
  to the match. Not checked yet: controls, sound, a full match, menus, saves.

Tools used: `tools/self2elf.py`; lldb (`C:\Program Files\LLVM\bin\lldb.exe`) attached to the
running emulator with a script that skips first-chance exceptions until the faulting `strcmp`
(launching the game under lldb froze it at start; attaching after the modules load works).

### Game speed and input lag

- Symptom: gameplay ran far too fast. Cause: NHL 15 hardcodes the PS4 TSC rate (1,610,784,134 Hz)
  and reads `rdtsc` itself (sim timer at vaddr 0x17fcb40, object 0x42d3c40: start TSC, unit
  table built from 1.61 GHz). On a 4.7 GHz host the sim ran about 2.9x fast.
- Runtime fix (nhl17 branch `exec-load-address`): patch the game's `rdtsc` reads so they return a
  TSC scaled to the PS4 rate. A linear sweep plus a raw `0F 31` scan, checked for branch targets
  and for the result being used; `rdtsc; ret` helpers and half-register reads included. 125
  reads patched in NHL 15. The runtime's own clocks use the same guest TSC.
- Proof the speed is now right: the sim thread waits at 0xee43a0 for a hardcoded 33,333,333 ns
  boundary (0x1fca055), so consoles run 30 sim steps per second; we measure 30.0. The clock
  rate depends on the period length: this intro game has 5-minute periods (clock about 6x);
  the Xbox One reference video (YouTube 6tFagtIon7A) has 2-minute periods (15.3x), ratio 5/2.
- Input lag: `scePadRead` with several samples handed out the oldest of 64 queued reports (the
  poll timer queues one every 4 ms), about 250 ms late. Fixed in the runtime: reads return the
  newest reports. Measured with the pad pipe and PrintWindow: menus react in about 100 ms;
  pausing during play takes about 0.5 s, which scales with the sim rate (the game waits for its
  sim). The sim tick backlog stays at 0-1 and the sim input ring stays empty.
- Not tested yet: NHL 17 on this branch. Work paused here; see PAUSED.md.
