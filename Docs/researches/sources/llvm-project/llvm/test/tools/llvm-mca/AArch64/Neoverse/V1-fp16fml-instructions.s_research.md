# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V1-fp16fml-instructions.s

Source group: `group-007043-9508e652ab0d`
Grouped report: `Docs/researches/groups/group-007043-9508e652ab0d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V1-fp16fml-instructions.s`
- Purpose: instruction-table coverage for FP16 fused multiply-add/subtract long instructions on Neoverse V1.
- Key configuration: `-instruction-tables` against `%p/../Inputs/fp16fml-instructions.s`.
- Important symbols/data: tests `fmlal`, `fmlal2`, `fmlsl`, `fmlsl2` in indexed-lane and full-vector forms.
- Observed model: all are `1` uOp and `0.25` reciprocal throughput; indexed-lane variants are much shorter latency (`2`) than full-vector forms (`5`).
- Dependencies/integration: all pressure lands uniformly on vector units `V1UnitV0..V3`, confirming they share the main vector FP backend in the V1 model.
- Risks/study notes: the indexed-vs-vector latency split is the main semantic encoded here; if LLVM ever models these forms differently by destination width or sign, this file will need expansion.
