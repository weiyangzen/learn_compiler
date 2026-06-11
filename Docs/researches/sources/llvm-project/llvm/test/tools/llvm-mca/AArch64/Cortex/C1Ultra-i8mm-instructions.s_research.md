# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-i8mm-instructions.s

Source group: `group-007027-7b7c2089ca10`
Grouped report: `Docs/researches/groups/group-007027-7b7c2089ca10_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-i8mm-instructions.s`
- Purpose: instruction-table coverage for integer 8-bit matrix-multiply and dot-product instructions.
- Configuration: `llvm-mca` consumes `%p/../Inputs/i8mm-instructions.s` with `-instruction-tables`.
- Important symbols/data: includes `smmla`, `ummla`, `usmmla`, `sudot`, and `usdot` lane/full forms. Every instruction is 1 uOp, latency 3, throughput 0.17, with even pressure across `C1UUnitV0`..`V5`.
- Dependencies/integration: validates the AArch64 I8MM scheduling classes for the C1 Ultra backend and keeps lane-indexed dot-product forms aligned with full-register forms.
- Risks: uniform expectations make this robust for broad regressions but weak for operand-form subtleties; if hardware modeling eventually distinguishes dot-product from matrix-multiply more sharply, this file will need restructuring rather than simple regeneration.
- Study notes: compared with BF16 tests, integer matrix/dot ops are modeled as cheaper than BF16 matrix multiply (`bfmmla`) and comparable to BF16 dot (`bfdot`) in latency/throughput.
