# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8/luti2-diagnostics.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/luti2-diagnostics.s`
Purpose: negative diagnostics for vector `luti2`. Important failures are bad lane indices and mismatched vector suffixes between result/table/input lanes. Dependencies/integration: `llvm-mc -mattr=+lut`. Risks/study notes: handy reference for lane ranges: `[0,3]` for `.16b`, `[0,7]` for `.8h`.
