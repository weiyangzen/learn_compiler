# Research: sources/llvm-project/llvm/test/MC/RISCV/XTHeadBa-invalid.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/XTHeadBa-invalid.s`
Purpose: negative parser/range test for T-Head address-generation instruction `th.addsl`. Important checks cover too few operands and immediate range enforcement `[0,3]`. Integration role: extension-specific diagnostic coverage for `+xtheadba`. Risk/study note: minimal but ensures the custom instruction’s extra immediate operand is validated distinctly from standard RISC-V ops.
