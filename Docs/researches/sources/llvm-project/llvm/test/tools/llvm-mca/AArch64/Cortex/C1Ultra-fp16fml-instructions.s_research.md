# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-fp16fml-instructions.s

Source group: `group-007027-7b7c2089ca10`
Grouped report: `Docs/researches/groups/group-007027-7b7c2089ca10_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-fp16fml-instructions.s`
- Purpose: instruction-table regression for FP16 fused multiply-long/subtract-long instruction families.
- Configuration: input comes from `%p/../Inputs/fp16fml-instructions.s`; `llvm-mca` runs with `-instruction-tables`.
- Important symbols/data: checks cover `fmlal`, `fmlal2`, `fmlsl`, `fmlsl2`, both lane and full-vector forms. Every variant is modeled identically: 1 uOp, latency 4, throughput 0.17, using only vector units.
- Dependencies/integration: validates that the C1 Ultra model collapses the FP16 FML long/sub long family into one schedule behavior despite operand-form differences.
- Risks: uniform treatment across all forms may be correct for this model, but it means this test would not catch a bug affecting only lane-indexed vs full-vector variants unless latency/resource usage changed separately.
- Study notes: a good reference point for comparing FP16 FML against BF16 and complex-number tests: FP16 long FML sits between simple converts and heavier matrix/BF16 accumulation ops in modeled latency.
