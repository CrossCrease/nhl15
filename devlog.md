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

Tools used: `tools/self2elf.py`; lldb (`C:\Program Files\LLVM\bin\lldb.exe`) attached to the
running emulator with a script that skips first-chance exceptions until the faulting `strcmp`
(launching the game under lldb froze it at start; attaching after the modules load works).
