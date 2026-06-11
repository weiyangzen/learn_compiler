# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/build-version-sdk-version.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/build-version-sdk-version.s`
Purpose: positive parser round-trip for `.build_version ... sdk_version ...` across `macos`, `ios`, `tvos`, `watchos`, and `xros`. The test only checks textual assembly output normalization, not object encoding. Integration role: protects pretty-printing and accepted platform spellings.
