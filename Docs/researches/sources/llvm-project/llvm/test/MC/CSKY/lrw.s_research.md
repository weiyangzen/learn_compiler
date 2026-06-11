# Research: sources/llvm-project/llvm/test/MC/CSKY/lrw.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/CSKY/lrw.s`
Purpose: comprehensive `lrw` test for symbol/section/local/absolute operands and instruction-size choice (`lrw16`, `lrw32`, `movi16`, `movi32`). Integration is literal-pool emission and address materialization, with risk around range heuristics and relocation placement.
