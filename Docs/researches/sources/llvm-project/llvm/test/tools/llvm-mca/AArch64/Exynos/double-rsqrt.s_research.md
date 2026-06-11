# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/double-rsqrt.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/double-rsqrt.s`
Purpose: same idea for reciprocal square root in double precision. Important sequence uses `fsqrt`, `fdiv`, `frsqrte`, repeated `frsqrts`, and `fmul`; M3 models `fsqrt` as dramatically slower (`25` latency, `26.00` throughput) than M4/M5. Dependencies/integration: exercises FP estimate/refinement pipes plus exact sqrt/divide. Risks/study notes: this file exposes the large generation jump in double-precision sqrt capability.
