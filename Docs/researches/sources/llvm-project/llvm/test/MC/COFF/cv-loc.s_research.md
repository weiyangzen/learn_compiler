# Research: sources/llvm-project/llvm/test/MC/COFF/cv-loc.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/cv-loc.s`
Purpose: tests ordinary `.cv_loc` line table generation across a main file and an included file. Important configuration is two `.cv_file` entries (`a.c`, `t.inc`), one `.cv_func_id`, and alternating `.cv_loc` records that should produce multiple filename segments in `FunctionLineTable`; integration is MC CodeView filename/column/is-stmt encoding, with risk around included-file boundaries and statement flag propagation.
