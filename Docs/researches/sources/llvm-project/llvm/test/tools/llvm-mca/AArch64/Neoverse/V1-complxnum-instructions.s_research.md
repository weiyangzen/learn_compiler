# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V1-complxnum-instructions.s

Source group: `group-007043-9508e652ab0d`
Grouped report: `Docs/researches/groups/group-007043-9508e652ab0d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V1-complxnum-instructions.s`
- Purpose: instruction-table coverage for Neoverse V1 complex-number SIMD ops.
- Key configuration: `-instruction-tables` against `%p/../Inputs/complxnum-instructions.s`.
- Important symbols/data: checks `fcadd` and `fcmla` in vector and lane-indexed forms, with rotations `#0`, `#90`, `#270`.
- Observed model: every listed op is `1` uOp, latency `4`, reciprocal throughput `0.25`, with evenly distributed pressure across `V1UnitV0..V3`.
- Dependencies/integration: validates that complex FP ops are hooked into the same vector execution resources as other advanced SIMD FP instructions in the V1 scheduling model.
- Risks/study notes: small but focused; any future distinction between lane and non-lane forms, or between `fcadd` and `fcmla`, would break this uniform expectation set.
