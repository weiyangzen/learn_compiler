# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/float-load.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/float-load.s`
Purpose: validates many scalar/vector FP load addressing modes. Important coverage includes literal loads, unscaled loads, post/pre-indexed forms, scaled register offsets, extended-register offsets, and paired loads `ldp`; q-register forms often cost extra uOps. Dependencies/integration: depends on memory-op decomposition and addressing-mode-specific scheduler entries. Risks/study notes: M5 consistently adds about one cycle of latency to many forms; extended-index addressing often costs extra uOps on M3/M4.
