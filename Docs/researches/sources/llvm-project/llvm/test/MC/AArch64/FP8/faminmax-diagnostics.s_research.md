# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8/faminmax-diagnostics.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/faminmax-diagnostics.s`
Purpose: negative diagnostics for FP8 `famax`/`famin`. Important failures are wrong vector widths and element-type mismatches across half/single/double variants. Dependencies/integration: `llvm-mc -mattr=+faminmax`. Risks/study notes: tight operand validation reference for this instruction family.
