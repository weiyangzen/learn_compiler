# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfvfwmacc-invalid.s

Source group: `group-006940-7a0c0a1b5b9f`
Grouped report: `Docs/researches/groups/group-006940-7a0c0a1b5b9f_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/xsfvfwmacc-invalid.s`
Purpose: Negative overlap tests for SiFive `sf.vfwmacc.4x4x4`.
Important symbols/configuration: Uses `+v,+xsfvfwmaccqqq`; checks overlap of `vd` with `vs1` and with `vs2`.
Dependencies/integration: Validates assembler register-group conflict logic for this matrix MAC instruction.
Risks/study notes: Small but important guardrail: positive encoding coverage elsewhere would miss illegal operand aliasing without this file.
