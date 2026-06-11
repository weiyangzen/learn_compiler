# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvbb-invalid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvbb-invalid.s`
Purpose: Negative overlap tests for `Zvbb` widening shift-left instructions.
Important symbols/configuration: Uses `+zve64x,+zvbb`; checks `vwsll.vv`, `.vx`, `.vi` with `vd` overlapping `vs2`.
Dependencies/integration: Covers operand validation for widening vector bit-manipulation ops.
Risks/study notes: This complements the positive `zvbb.s` file, which mostly tests opcode availability rather than illegal widening overlap.
