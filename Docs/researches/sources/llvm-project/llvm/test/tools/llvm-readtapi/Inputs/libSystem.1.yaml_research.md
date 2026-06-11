# Research: sources/llvm-project/llvm/test/tools/llvm-readtapi/Inputs/libSystem.1.yaml

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readtapi/Inputs/libSystem.1.yaml`
- Purpose/integration: compact readtapi Mach-O dylib fixture centered on versioning/load-command metadata.
- Key/risk/study: it contains `LC_ID_DYLIB`, two `LC_BUILD_VERSION` commands for different platforms, and a legacy `LC_VERSION_MIN_MACOSX`; the point is coexistence of modern and legacy platform/version records.
