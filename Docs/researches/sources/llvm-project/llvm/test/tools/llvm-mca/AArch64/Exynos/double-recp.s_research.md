# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/double-recp.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/double-recp.s`
Purpose: contrasts true double-precision divide with a Newton-Raphson reciprocal sequence. Key instructions are `fdiv d30,...`, `frecpe`, repeated `frecps`, and `fmul`; M3 has slightly slower `fdiv` and `frecpe` than M4/M5. Dependencies/integration: ties together scalar FP divide, estimate, and multiply models in a realistic refinement idiom. Risks/study notes: useful for studying approximate reciprocal pipelines versus exact divide latency.
