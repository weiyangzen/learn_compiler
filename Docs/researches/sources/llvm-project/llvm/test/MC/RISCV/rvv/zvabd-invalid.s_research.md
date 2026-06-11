# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/zvabd-invalid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/zvabd-invalid.s`
Purpose: Negative overlap tests for `Zvabd` widening absolute-difference instructions.
Important symbols/configuration: Uses `+zve64x,+experimental-zvabd`; checks `vwabda.vv` and `vwabdau.vv` with `vd` overlapping `vs1`.
Dependencies/integration: Validates generic vector register-group overlap logic for the experimental extension.
Risks/study notes: Column-specific diagnostics are asserted. Useful as a minimal example of widening destination group constraints.
