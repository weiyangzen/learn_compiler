# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/asimd-st3.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/asimd-st3.s`
Purpose: validates `st3` structured-store modeling. Important symbols are scalar-lane and full-vector forms across plain/immediate/register writeback addressing; M3 costs explode to 7-9 uOps and 14-16 cycle latency, while M4/M5 keep much smaller numbers. Dependencies/integration: exercises multi-register vector store decomposition in the backend model. Risks/study notes: structured stores are one of the clearest places where Exynos models intentionally diverge by generation.
