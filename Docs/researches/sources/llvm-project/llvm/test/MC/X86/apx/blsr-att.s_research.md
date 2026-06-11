# Research: sources/llvm-project/llvm/test/MC/X86/apx/blsr-att.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/blsr-att.s`
- Purpose: AT&T encoding test for APX `blsr`.
- Important details: tests decorated classic forms and undecorated extended-register forms over register and memory sources, 32/64-bit widths, with exact EVEX encodings and i386 rejection.
- Integration/risk/study notes: same integration role as other unary BMI APX files; especially useful for regression detection when opcode tables are bulk-edited.
