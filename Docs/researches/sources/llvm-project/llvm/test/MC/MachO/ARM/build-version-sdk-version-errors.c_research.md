# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/build-version-sdk-version-errors.c

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/build-version-sdk-version-errors.c`
Purpose: negative coverage for the optional `sdk_version` clause on `.build_version`. It checks missing commas, non-integer tokens, and out-of-range SDK minor/subminor values. Study note: despite the `.c` suffix, this is assembler input.
