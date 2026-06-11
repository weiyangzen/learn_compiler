# Research: sources/llvm-project/llvm/test/MC/MachO/osx-version-min-load-command-with-sdk-errors.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/osx-version-min-load-command-with-sdk-errors.s`
Purpose: negative parser coverage for the `sdk_version` clause on legacy `.macosx_version_min`. It checks missing minor-version commas and missing integers. Study note: legacy and `.build_version` SDK parsers are exercised separately in this directory.
