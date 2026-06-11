# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Premium-fp16fml-instructions.s

Source group: `group-007024-b858f9a1f9d6`
Grouped report: `Docs/researches/groups/group-007024-b858f9a1f9d6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Premium-fp16fml-instructions.s`
Purpose: instruction-table regression for FP16 fused multiply-long/subtract-long instructions.

Important symbols/configuration: `RUN` consumes `../Inputs/fp16fml-instructions.s`. Covered instructions are `fmlal`, `fmlal2`, `fmlsl`, `fmlsl2` in lane and full-vector forms. All are modeled as `1` uOp, latency `4`, throughput `0.50`. Resource pressure is exclusively `C1PUnitV0/V1`, totaling `8.00` on each per iteration.

Dependencies/integration role: depends on external input plus llvm-mca/FileCheck. It confirms that FP16 FML extension ops share a common vector execution profile in the `c1-premium` scheduler.

Risks/study notes: because every listed form shares identical numbers, this test mainly guards consistency across encodings rather than differentiating microarchitectural behavior. Useful as a compact reference for “FP16 FML == vector-only, 4-cycle, half-cycle throughput” in this model.
