# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/float-rsqrt.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/float-rsqrt.s`
Purpose: single-precision reciprocal sqrt benchmark sequence. Important instructions are `fsqrt`, `fdiv`, `frsqrte`, `frsqrts`, and `fmul`; M3 has much slower exact sqrt than M4/M5, while estimate/refinement stays cheap across all. Dependencies/integration: same FP estimate pipeline coverage as the double variant, but for `s` precision. Risks/study notes: good for validating precision-specific cost tables rather than just opcode-family behavior.
