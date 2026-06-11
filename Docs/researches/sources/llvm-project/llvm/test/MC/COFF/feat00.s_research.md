# Research: sources/llvm-project/llvm/test/MC/COFF/feat00.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/feat00.s`
Purpose: validates absolute external symbol handling for the special `@feat.00` name. Important symbols are `"@feat.00" = 123` and `.globl @feat.00`; integration is COFF symbol-table encoding for feature markers, with minimal risk beyond preserving absolute value and external storage class.
