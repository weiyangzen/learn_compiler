# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/divide-multiply.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/divide-multiply.s`
Purpose: compares integer divide and multiply-family costs on Exynos. Important symbols are `sdiv`, `udiv`, `mul`, `msub`, `smull`, `umulh`; M5 is modeled faster than M3/M4 for both divide and multiply latencies. Dependencies/integration: exercises integer divide/multiply pipeline definitions. Risks/study notes: block throughput is dominated by division; use this file when checking whether a scheduler change accidentally regresses long-latency integer ops.
