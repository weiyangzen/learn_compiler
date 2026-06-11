# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/vmask-carry-in.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/vmask-carry-in.s`
Purpose: structural MCInst test proving carry-in/mask operands for merge/add-with-carry/sub-with-borrow instructions are materialized as explicit `MCOperand`s. Important configuration is `-show-inst` with `CHECK-COUNT-4: MCOperand Reg` or explicit `Reg/Imm/Reg` sequences for immediate variants. Integration role: this is lower-level than normal asm/disasm tests; it checks operand model shape inside the MC layer, not just printed syntax. Study note: it specifically distinguishes `v0` carry-in mask operands from regular masked execution `v0.t`.
