# Research: sources/llvm-project/llvm/test/MC/X86/apx/bzhi-att.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/bzhi-att.s`
- Purpose: AT&T encoding test for APX `bzhi`.
- Important details: includes `{nf}` and `{evex}` decorated classic forms, undecorated extended-register APX forms, register and memory second-source cases, and 32/64-bit widths with exact bytes.
- Integration/risk/study notes: structurally similar to `bextr`/`andn`; the main study point is APX support for BMI2 ternary instructions with both decorator testing and extended-register expansion.
