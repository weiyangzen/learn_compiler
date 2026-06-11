# Research: sources/llvm-project/llvm/utils/gn/secondary/lld/ELF/BUILD.gn

Source group: `group-007288-cef2409f4db8`
Grouped report: `Docs/researches/groups/group-007288-cef2409f4db8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/lld/ELF/BUILD.gn`
Builds the ELF backend as `lldELF`, with a TableGen-generated options parser and a large architecture-specific source list under `Arch/`. Integration is as a backend library for the unified `lld` executable; study should track how target-specific logic is isolated here, and risk lies in the wide arch matrix and reliance on `TargetsToBuild`.
