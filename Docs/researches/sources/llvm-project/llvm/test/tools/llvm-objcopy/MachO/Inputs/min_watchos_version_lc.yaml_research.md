# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/min_watchos_version_lc.yaml

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/min_watchos_version_lc.yaml`
- Purpose: Minimal Mach-O fixture for `LC_VERSION_MIN_WATCHOS`.
- Dependencies/integration/risk/study notes: Like the other `min_*_version_lc.yaml` files, it checks that objcopy or readers do not special-case only one legacy platform command. Study it as a “single feature per file” pattern.
