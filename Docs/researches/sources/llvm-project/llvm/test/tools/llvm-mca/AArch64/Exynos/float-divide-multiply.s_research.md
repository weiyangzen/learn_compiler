# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/float-divide-multiply.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/float-divide-multiply.s`
Purpose: broad FP arithmetic survey across half/single/double precision on Exynos. Important symbols are `fdiv`, `fmul`, `fmadd`, and `fsqrt` for `h/s/d`; M3 skips unsupported half-precision parse cases, so its expected instruction count is lower than M4/M5. Dependencies/integration: depends on per-core FP feature support plus scheduler costs by precision. Risks/study notes: this file is valuable because it simultaneously tests parse support and performance modeling, especially the strong M5 gains for half/single divide and sqrt.
