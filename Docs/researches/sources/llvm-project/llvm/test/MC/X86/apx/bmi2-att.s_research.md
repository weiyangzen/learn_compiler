# Research: sources/llvm-project/llvm/test/MC/X86/apx/bmi2-att.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/bmi2-att.s`
- Purpose: broad AT&T encoding test for APX forms of BMI2 instructions: `mulx`, `pdep`, `pext`, `rorx`, `sarx`, `shlx`, `shrx`.
- Important details: groups instructions by mnemonic; uses `{evex}` on baseline-register cases and undecorated APX extended-register cases, with register and memory operands, immediate rotation counts for `rorx`, and `ERROR-COUNT-56` for i386 rejection.
- Integration/risk/study notes: this is a major opcode-table regression net for APX BMI2 support; key edges are ternary operand ordering, immediate placement for `rorx`, and distinct EVEX payload bits across closely related shifts/extract/deposit instructions.
