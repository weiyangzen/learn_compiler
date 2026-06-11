# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Premium-i8mm-instructions.s

Source group: `group-007024-b858f9a1f9d6`
Grouped report: `Docs/researches/groups/group-007024-b858f9a1f9d6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Premium-i8mm-instructions.s`
Purpose: instruction-table regression for integer 8-bit matrix multiply and mixed-sign dot-product instructions.

Important symbols/configuration: `RUN` uses `../Inputs/i8mm-instructions.s`. Covered ops are `smmla`, `sudot`, `ummla`, `usdot`, `usmmla`. Every form is modeled as `1` uOp, latency `3`, throughput `0.50`, with vector-only pressure on `C1PUnitV0/V1` and total per-iteration pressure `4.50` on each.

Dependencies/integration role: depends on llvm-mca/FileCheck and the external input set. It validates the `c1-premium` schedule model for I8MM and related dot-product instructions, complementing the BF16 and FP16 matrix tests in nearby files.

Risks/study notes: all listed ops collapse to the same performance envelope, so the test emphasizes class membership more than nuanced differentiation. Good comparison file against the BF16 test: I8MM ops here are cheaper than BF16 matrix ops in latency terms.
