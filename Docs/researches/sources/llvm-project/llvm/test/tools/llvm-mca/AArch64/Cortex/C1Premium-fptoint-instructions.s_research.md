# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Premium-fptoint-instructions.s

Source group: `group-007024-b858f9a1f9d6`
Grouped report: `Docs/researches/groups/group-007024-b858f9a1f9d6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Premium-fptoint-instructions.s`
Purpose: instruction-table regression for floating-point rounding-to-integer vector instructions.

Important symbols/configuration: tested ops are `frint32x`, `frint32z`, `frint64x`, `frint64z` in `v0.2d`, `v0.2s`, and `v0.4s` forms. `RUN` points at `../Inputs/fptoint-instructions.s`. All forms are `1` uOp, latency `3`, throughput `0.50`, with all pressure on `C1PUnitV0/V1`.

Dependencies/integration role: same llvm-mca/FileCheck plus external input pattern as other instruction-table tests. It pins the schedule model for FP-to-int rounding family without involving scalar integer or load/store resources.

Risks/study notes: only rounding instructions visible here; conversion-to-GPR behavior is not covered. The study value is the uniformity across 32-bit/64-bit and 2-lane/4-lane vector forms, suggesting the model treats them as the same vector pipeline class.
