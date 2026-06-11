# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvksh-invalid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvksh-invalid.s`
Purpose: Negative overlap tests for SM3 hash instructions.
Important symbols/configuration: Uses `+zve64x,+zvksh`; checks `vsm3me.vv` and `vsm3c.vi` with `vd` overlapping forbidden source groups.
Dependencies/integration: Validates operand hazard logic for hash instructions.
Risks/study notes: The invalid `vsm3c.vi` case implies the immediate form still has vector group overlap constraints via its source operand.
