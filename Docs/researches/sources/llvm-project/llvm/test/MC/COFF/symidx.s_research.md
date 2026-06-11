# Research: sources/llvm-project/llvm/test/MC/COFF/symidx.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/symidx.s`
Purpose: tests `.symidx` emission of symbol-table indices into data. Important symbols are `foo`, `bar`, and the two `.symidx` directives; integration is COFF-specific index relocation/value emission, with risk around symbol ordering dependence.
