# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/asimd-st2.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/asimd-st2.s`
Purpose: checks `st2` interleaved stores on Exynos. Key observations are very heavy M3 costs versus compact M4/M5 models, with `v0.2d,v1.2d` forms slightly more expensive than scalar-lane equivalents. Dependencies/integration: depends on store alias modeling and AdvSIMD structured-store scheduler entries. Risks/study notes: post-index adds uOps on M4/M5, but RThroughput often stays flat; this file is useful for distinguishing data-width cost from address-update cost.
