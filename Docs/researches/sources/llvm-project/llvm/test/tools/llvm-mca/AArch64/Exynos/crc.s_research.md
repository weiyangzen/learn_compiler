# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/crc.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/crc.s`
Purpose: verifies CRC instruction scheduling on Exynos. Important symbols are dependent pairs of `crc32w` and `crc32cx`; M3/M5 model 0.50 reciprocal throughput, while M4 models 1.00. Dependencies/integration: tied to integer-special-function pipeline modeling rather than memory or FP units. Risks/study notes: the dependency chains make IPC differences visible even though every instruction remains single-uop and 2-cycle latency.
