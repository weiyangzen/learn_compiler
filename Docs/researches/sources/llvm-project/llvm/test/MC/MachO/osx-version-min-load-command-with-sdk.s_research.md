# Research: sources/llvm-project/llvm/test/MC/MachO/osx-version-min-load-command-with-sdk.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/osx-version-min-load-command-with-sdk.s`
Purpose: positive encoding test for `.macosx_version_min ... sdk_version ...`, expecting `LC_VERSION_MIN_MACOSX` with both `Version` and `SDK` fields populated. Integration role: legacy SDK field encoding coverage.
