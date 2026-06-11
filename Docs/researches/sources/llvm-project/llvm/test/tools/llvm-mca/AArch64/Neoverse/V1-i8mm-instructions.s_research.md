# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V1-i8mm-instructions.s

Source group: `group-007043-9508e652ab0d`
Grouped report: `Docs/researches/groups/group-007043-9508e652ab0d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V1-i8mm-instructions.s`
- Purpose: instruction-table regression for integer 8-bit matrix multiply and mixed-sign dot-product instructions on Neoverse V1.
- Key configuration: `-instruction-tables` against `%p/../Inputs/i8mm-instructions.s`.
- Important symbols/data: validates `smmla`, `ummla`, `usmmla`, plus `sudot` and `usdot` in lane-indexed and full-vector forms.
- Observed model: every listed op is `1` uOp, latency `3`, reciprocal throughput `0.25`, with uniform pressure over `V1UnitV0..V3`.
- Dependencies/integration: complements the BF16 and complex-number tests by covering the integer matrix-math side of the AArch64 vector scheduler model.
- Risks/study notes: this file intentionally asserts uniformity; if the backend later distinguishes lane-indexed dot forms from matrix forms, the current checks will be too coarse.
