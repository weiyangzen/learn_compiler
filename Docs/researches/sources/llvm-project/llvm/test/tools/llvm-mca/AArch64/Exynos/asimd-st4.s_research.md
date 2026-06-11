# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/asimd-st4.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/asimd-st4.s`
Purpose: covers the heaviest structured store family, `st4`, across Exynos M3/M4/M5. Key expectations show M3 assigning 7-9 uOps and very long latencies, versus flatter M4/M5 behavior with 2-6 uOps depending on form. Dependencies/integration: validates AdvSIMD store scheduling, store-resource pressure, and writeback decomposition. Risks/study notes: because the file checks only modeled numbers, any rebalancing of store-pipe abstractions will require broad expectation updates.
