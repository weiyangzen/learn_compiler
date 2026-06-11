# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/zero-latency-move.s

Source group: `group-007030-4adc437fe5d7`
Grouped report: `Docs/researches/groups/group-007030-4adc437fe5d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Exynos/zero-latency-move.s`
Purpose: checks recognized zero-latency move-like instructions and move-folding idioms on Exynos. Important symbols are register `mov`, immediate `mov`, `adr`, `adrp`, `movi`, and `fmov`; the test distinguishes true zero-latency moves from nearby non-zero ops like `add` and the literal `ldr`. Dependencies/integration: tied to special-case latency modeling and alias instruction canonicalization. Risks/study notes: `fmov s0, s1` is not zero-latency here, and M5 even models it slower than M3/M4; this file documents that boundary clearly.
