# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/asimd-ld3.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/asimd-ld3.s`
Purpose: characterizes `ld3` structured loads, including `ld3r`, on Exynos. Important symbols are the six base forms repeated for no-writeback, immediate post-index, and register post-index; expected tables show large model divergence, especially M3’s very high RThroughput for full `ld3` versus M5’s surprisingly low 1.50. Dependencies/integration: stresses microarchitectural modeling for deinterleaving three-register loads. Risks/study notes: this file is a good indicator that M5’s model assumes much better overlap/pipe capacity for `ld3` than M3/M4.
