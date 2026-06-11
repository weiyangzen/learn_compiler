# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvkned-invalid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvkned-invalid.s`
Purpose: Negative overlap tests for vector AES single-round instructions.
Important symbols/configuration: Uses `+zve64x,+zvkned`; checks `vaesdf/ef/dm/em/esz.vs` with destination overlapping source.
Dependencies/integration: Assembler operand validation for crypto vector-scalar AES forms.
Risks/study notes: `.vs` crypto operations have stricter overlap rules than plain scalar ops; this file documents those hazards.
