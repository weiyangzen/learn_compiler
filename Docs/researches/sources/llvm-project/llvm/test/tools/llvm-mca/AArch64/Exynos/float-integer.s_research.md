# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/float-integer.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/float-integer.s`
Purpose: checks FP/int conversion and bit-move instructions on Exynos. Important symbols include `scvtf`, `fcvtzs`, immediate `fmov`, GP<->FP register moves, and lane moves involving `v?.d[1]`; M3 again skips unsupported half-precision forms, reducing instruction totals. Dependencies/integration: exercises instruction support, conversion pipelines, and cross-domain move lowering/uOp splitting. Risks/study notes: `fmov v?.d[1], x?` and the reverse are the notable heavy cases; good file for spotting extra uOps added by subregister/lane paths.
