# Research: sources/llvm-project/llvm/test/MC/X86/apx/bextr-att.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/bextr-att.s`
- Purpose: AT&T encoding coverage for APX `bextr`.
- Important details: tests `{nf}` and `{evex}` decorated classic-register forms plus undecorated extended-register APX forms, with both register and memory second source operands and 32/64-bit widths.
- Integration/risk/study notes: similar structure to `andn`; risk areas are EVEX payload bits and correct assignment of control/input/destination operands in ternary encodings.
