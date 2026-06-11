# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-predres-error.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-predres-error.s`
Negative test for prediction restriction instructions `cfp`, `dvp`, and `cpp`. It checks both semantic operand requirements (`rctx` must be paired with a register) and rejection of extra operands. This ensures the assembler treats these as specialized system operations rather than generic two-register instructions.
