# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/asimd-ld2.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/asimd-ld2.s`
Purpose: tests `ld2`/`ld2r` interleaved loads on Exynos. Key coverage spans lane loads, replicated loads, full structure loads, and both immediate/register writeback forms, with notable cross-core throughput differences: full `ld2` is much more expensive on M3/M5 than M4. Dependencies/integration: tied to AdvSIMD structured-load lowering and scheduler resource definitions. Risks/study notes: replicated loads are cheap relative to full deinterleaving loads; writeback costs extra uOps but not usually extra throughput on these models.
