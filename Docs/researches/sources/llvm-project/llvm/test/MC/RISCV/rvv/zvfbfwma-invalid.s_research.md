# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvfbfwma-invalid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvfbfwma-invalid.s`
Purpose: Negative test ensuring `zvfbfwma` does not implicitly enable scalar half-precision conversion instructions.
Important symbols/configuration: Uses `+zvfbfwma,+d`; attempts `fcvt.*.h` forms and expects `Zfh`/`Zfhmin` requirements.
Dependencies/integration: Checks feature separation between vector BF16 widening MAC support and scalar half-float ISA support.
Risks/study notes: Important semantic boundary: extension implication should not leak unrelated scalar instructions.
