# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Premium-complxnum-instructions.s

Source group: `group-007024-b858f9a1f9d6`
Grouped report: `Docs/researches/groups/group-007024-b858f9a1f9d6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Premium-complxnum-instructions.s`
Purpose: instruction-table regression for complex-number SIMD instructions on `c1-premium`.

Important symbols/configuration: `RUN` feeds `../Inputs/complxnum-instructions.s` into `llvm-mca` with `-instruction-tables`. Covered instructions are `fcadd` and `fcmla`. Expected costs: `fcadd` is `1` uOp, latency `3`, throughput `0.50`; `fcmla` is `1` uOp, latency `5`, throughput `0.50`. Resource pressure is entirely on `C1PUnitV0/V1`, with total per-iteration pressure `2.00` on each vector unit.

Dependencies/integration role: depends on `llvm-mca`, `FileCheck`, and the external instruction input. This is a focused schedule-model check that complex arithmetic stays mapped to vector execution resources and that `fcmla` remains more expensive than `fcadd`.

Risks/study notes: narrow coverage: only four instruction forms are asserted, so syntax variants outside the input file are not visible here. The useful study point is the latency distinction between add-style complex ops and multiply-accumulate complex ops while throughput remains identical.
