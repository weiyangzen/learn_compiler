# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-i8mm-instructions.s

Source group: `group-007022-81655283fc2e`
Grouped report: `Docs/researches/groups/group-007022-81655283fc2e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-i8mm-instructions.s`
- Purpose: auto-generated regression for AArch64 integer 8-bit matrix/dot-product instructions under the C1 Nano scheduling model.
- Configuration: RUN reads `../Inputs/i8mm-instructions.s`; this file also contains the same suspicious stray `-instructions.s | FileCheck %s` line.
- Important symbols: `smmla`, `ummla`, `usmmla` use `C1NanoUnitVALU0/1`; `sudot`/`usdot` variants use `C1NanoUnitVMAC0/1`. All visible ops are `1` uOp, `Latency 4`, `RThroughput 0.50`.
- Integration role: checks that LLVM distinguishes matrix-multiply-class ops from dot-product-class ops in the microarchitecture model rather than flattening them onto one unit family.
- Risks: resource-class separation is the interesting part, so any backend retune will produce meaningful but noisy diffs; the stray text line again suggests test-generation cleanup issues.
- Study notes: this file is useful for spotting the model’s internal split between “MMLA-like” vector ALU execution and “DOT-like” VMAC execution.
