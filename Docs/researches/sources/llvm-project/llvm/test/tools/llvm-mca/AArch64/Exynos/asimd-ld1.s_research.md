# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/asimd-ld1.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/asimd-ld1.s`
Purpose: covers single-structure ASIMD `ld1` family throughput/latency across element widths, register counts, and addressing modes on Exynos cores. Important symbols/configuration are scalar lane loads, replicated loads (`ld1r`), vector list loads of 1-4 registers, plus immediate and register post-index variants; checks include full per-instruction uOp/latency/RThroughput tables for M3/M4/M5. Dependencies/integration: exercises decoder + scheduler modeling for complex AArch64 AdvSIMD memory ops. Risks/study notes: post-index usually adds one uOp; M5 generally increases latency by one cycle versus M3/M4; wide multi-register loads dominate total block throughput.
