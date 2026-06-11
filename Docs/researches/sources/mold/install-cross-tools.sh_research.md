# Research: sources/mold/install-cross-tools.sh

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/install-cross-tools.sh`
- Purpose: Debian-family helper installing cross GCC/G++ packages and `qemu-user` for cross-target testing.
- Important symbols/config: apt install list covers `i686`, `aarch64`, `arm`, `riscv64`, `powerpc`, `powerpc64`, `powerpc64le`, `s390x`, `sparc64`, `m68k`, `sh4`.
- Dependencies/integration: supports `-DMOLD_ENABLE_QEMU_TESTS=1` workflows noted in comments and is called from CI.
- Risks/study notes: distro support is intentionally narrow; relies on package names staying stable in Debian/Ubuntu repos.
