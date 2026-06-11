# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/min_macos_version_lc.yaml

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/min_macos_version_lc.yaml`
- Purpose: Same pattern as above, but for `LC_VERSION_MIN_MACOSX`. It provides a minimal macOS version-load-command fixture.
- Dependencies/integration/risk/study notes: The interesting field is the command kind, not the common header values. Together with sibling files, it forms coverage across platform-specific legacy version commands.
