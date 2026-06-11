# Research: sources/llvm-project/llvm/test/MC/COFF/secrel32-undef.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/secrel32-undef.s`
Purpose: regression that `.secrel32` and `.secidx` against undefined symbols are allowed and emitted as relocations. Important symbols are undefined `bar` and `baz`; integration is compatibility with linker-provided symbols/debug info, with risk around over-eager assembler-side resolution.
