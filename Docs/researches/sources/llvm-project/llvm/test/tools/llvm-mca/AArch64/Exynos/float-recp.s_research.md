# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/float-recp.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/float-recp.s`
Purpose: single-precision reciprocal counterpart to `double-recp.s`. Key symbols are exact `fdiv s30,...` and a shorter refinement loop using `frecpe/frecps/fmul`; M5 models the best exact divide throughput, M3 the worst. Dependencies/integration: scalar single-precision FP estimate/divide scheduling. Risks/study notes: a compact test for how much the model prefers iterative reciprocal over hardware divide.
