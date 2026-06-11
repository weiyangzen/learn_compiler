# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/build-version.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/build-version.s`
Purpose: positive parser/pretty-printer test for `.build_version` without SDK clauses. It validates normalization of omitted trailing zeroes and support for multiple Darwin platforms including `xros`. Risk is mostly parser drift.
