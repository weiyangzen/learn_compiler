# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Falkor/zero-latency-store.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Falkor/zero-latency-store.s`
Purpose: verifies Falkor’s zero-latency store treatment for `stp d0, d1, [x0]`. Important config uses `-iterations=2` and checks latency `0`, two uOps per instruction, and explicit resource-pressure placement on `FalkorUnitST` and `FalkorUnitVSD`. Dependencies/integration: exercises Falkor-specific store modeling and resource-pressure reporting rather than AArch64 Exynos/Cortex models. Risks/study notes: despite zero latency, the instruction still consumes backend store resources; this test guards that distinction.
