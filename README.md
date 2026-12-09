# CrossCrease NHL 15

CrossCrease NHL 15 brings **NHL 15 (PS4)** to PC through the CrossCrease launcher, with the goal of
playing it as well as CrossCrease NHL 17, online included.

> Status: early. The CrossCrease launcher (0.15.1 pre-release) installs NHL 15 from your own .pkg
> files and starts it on the CrossCrease runtime. On a development build of the
> runtime the game now starts and reaches a match; the released runtime still crashes during
> start-up. See [devlog.md](devlog.md). Not playable through the launcher yet.
>
> **Paused since 2026-12-09.** Where to pick up: [PAUSED.md](PAUSED.md).

## How it is built

NHL 15 and NHL 17 share their engine, so NHL 15 runs on the **CrossCrease NHL 17 runtime**: the
shadPS4-based emulator from [CrossCrease/nhl17](https://github.com/CrossCrease/nhl17). Emulator
fixes that NHL 15 needs go into that runtime as general emulation fixes (no game-specific
hacks), so both games share them. This project holds what is specific to NHL 15: its start
program, patches, packaging and documentation.

You supply your own copy of the game. No game files, keys or other user data are part of this
repository or its releases.

## Supported game

| Game | Platform | Title ID | Version |
| --- | --- | --- | --- |
| NHL 15 | PS4 | CUSA00561 (Europe) | 1.00 |

Other regions and the game update are not checked yet.

## Layout

```text
tools/        developer tools (self2elf.py; run_nhl15.ps1 starts the game, control_nhl15.ps1
              presses buttons and takes screenshots through the pad pipe)
PAUSED.md     where the work stands and what comes next
devlog.md     runtime and emulation work log
CHANGELOG.md  changes per release
```

Ignored local folders: `CUSA*/` (the installed game), `runtime/` (local runtime copy), `data/`
(emulator data: saves, logs, shader cache) and `artifacts/` (research output).

## Development run

```powershell
# Local runtime copy: the runtime folder of the NHL 17 runtime package
.\runtime\shadPS4.exe -g "<game folder>\eboot.bin"   # working directory: .\data
```

The emulator keeps its data in `user\` under the working directory.

## License

The runtime is shadPS4 (GPL-2.0-or-later); see the NHL 17 project for its license and
attribution. NHL is a trademark of the National Hockey League; NHL 15 is a game by EA Sports.
CrossCrease is not affiliated with either.
