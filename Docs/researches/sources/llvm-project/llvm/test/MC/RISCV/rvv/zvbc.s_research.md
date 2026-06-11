# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvbc.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvbc.s`
Purpose: Positive coverage for vector carryless multiply instructions.
Important symbols/configuration: Tests both `+zve64x,+zvbc` and `+zve32x,+experimental-zvbc32e`; instructions are `vclmul.vv/vx` and `vclmulh.vv/vx`.
Dependencies/integration: Verifies that LLVM accepts either `Zvbc` or `Zvbc32e` and emits a shared diagnostic message mentioning both.
Risks/study notes: This is a compact study case for one instruction family being enabled by two related feature names with different minimum vector base requirements.
