# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/asimd-ld4.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/asimd-ld4.s`
Purpose: same pattern as `ld3`, but for four-register structured loads. Key data shows `ld4r` is materially cheaper than full `ld4`; M3 models very high RThroughput (`12.00`) for full `ld4`, while M4/M5 reduce that to `6.00`/`4.00`. Dependencies/integration: validates the heaviest AdvSIMD load forms and their writeback variants against Exynos scheduler tables. Risks/study notes: this file is likely to break if resource partitioning for vector load units changes, since structured loads multiply both uOps and latency quickly.
