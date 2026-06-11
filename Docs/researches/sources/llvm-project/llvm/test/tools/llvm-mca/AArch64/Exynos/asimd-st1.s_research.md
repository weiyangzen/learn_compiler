# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/asimd-st1.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/asimd-st1.s`
Purpose: tests single-structure ASIMD `st1` stores on Exynos, with `-noalias=false` so store aliasing is not artificially ignored. Important coverage spans lane stores, vector list stores of 1-4 registers, and both immediate/register post-index forms. Dependencies/integration: validates store-side cost modeling and writeback uOp accounting for AdvSIMD stores. Risks/study notes: M3 treats many forms as much heavier than M4/M5; unlike loads, many store throughputs scale almost linearly with number of stored registers.
