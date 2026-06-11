# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/float-store.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/float-store.s`
Purpose: FP/scalar/vector store addressing-mode coverage on Exynos, analogous to `float-load.s`. Important forms include unscaled/store-with-writeback/register-offset/extended-offset and paired stores `stp`; q-register stores often expand to 2 uOps for indexed forms. Dependencies/integration: exercises store-side decomposition and the effect of addressing modes on uOp count. Risks/study notes: M3 models all stores at 1.00 throughput, while M4/M5 are generally 0.50 except wider paired q stores.
