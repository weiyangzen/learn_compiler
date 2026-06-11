# Research: sources/llvm-project/llvm/test/MC/RISCV/smrnmi-invalid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/smrnmi-invalid.s`
Purpose: negative operand test for `mnret`. Important config: `mnret 0x10` must fail under `+smrnmi`, proving no operands are accepted. Dependencies/integration: parser-shape regression for a privileged return instruction; risk/study note: minimal but precise.
