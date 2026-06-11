# Research: sources/llvm-project/llvm/test/MC/RISCV/xtheadcondmov-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xtheadcondmov-invalid.s`
Negative tests for T-Head conditional-move instructions `th.mveqz` and `th.mvnez`. It ensures exact three-operand form, rejecting too few operands, extra operands, and immediates where a register is required. Integration role is simple parser coverage for a small extension. Risk: no feature-disabled path is exercised here. Study note: compared with Qualcomm conditional-move files, this is a much smaller, standard register-only feature.
