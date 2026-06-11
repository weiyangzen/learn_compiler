# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/min_iphoneos_version_lc.yaml

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/min_iphoneos_version_lc.yaml`
- Purpose: Minimal Mach-O containing only an `LC_VERSION_MIN_IPHONEOS` load command. It isolates version-load-command handling from all other Mach-O features.
- Dependencies/integration/risk/study notes: Uses a single-command `LoadCommands` array with `version: 327680`. Study note: this family of fixtures is about load-command recognition and preservation, not executable semantics.
