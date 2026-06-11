# Research: sources/mold/.github/workflows/install-extras.sh

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/.github/workflows/install-extras.sh`
- Purpose: CI provisioning script for extra cross toolchains and emulators not covered by distro packages.
- Important symbols/config: installs RISC-V 32-bit, LoongArch64, ARM big-endian, AArch64 big-endian, SH4 big-endian toolchains, and Intel SDE; creates compatibility symlinks/wrapper launchers under `/usr/bin` and `/usr/local/bin`.
- Dependencies/integration: fetched by CI multi-arch job; relies on `wget`, `tar`, GitHub release artifacts, Bootlin toolchains, Intel download mirror.
- Risks/study notes: heavy dependence on remote binary URLs and hardcoded version timestamps; wrapper scripts are written with raw shell command text, so correct quoting/path assumptions matter.
