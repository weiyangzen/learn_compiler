# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8/luti4-diagnostics.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/luti4-diagnostics.s`
Purpose: negative diagnostics for vector `luti4`. Important failures cover lane ranges, non-consecutive table vector lists, and invalid suffix combinations. Dependencies/integration: `llvm-mc -mattr=+lut`. Risks/study notes: `luti4` accepts either one `.16b` table vector or two `.8h` vectors; the invalid cases make that contract clear.
