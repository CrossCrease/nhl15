# Changelog

All notable changes to CrossCrease NHL 15 are documented here. The project uses
[semantic versioning](https://semver.org/).

## Unreleased

- Project started: README, devlog and the `tools/self2elf.py` developer tool. NHL 15 starts and
  reaches a match on a development build of the CrossCrease runtime (fixed-address executable
  loading); not in a release yet.
- Developer tools: `tools/run_nhl15.ps1` starts the game on a development runtime (ASLR policy,
  pad pipe, 1280x720) and `tools/control_nhl15.ps1` drives it in the background.
- Gameplay runs at the console's speed on the development runtime (guest TSC); input reaches the
  game without the old pad-queue delay. Work paused; see PAUSED.md.
