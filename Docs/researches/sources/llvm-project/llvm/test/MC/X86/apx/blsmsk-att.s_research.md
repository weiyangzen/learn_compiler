# Research: sources/llvm-project/llvm/test/MC/X86/apx/blsmsk-att.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/blsmsk-att.s`
- Purpose: AT&T encoding coverage for APX `blsmsk`.
- Important details: same structure as `blsi-att.s`: `{nf}`/`{evex}` decorated classic forms, extended-register APX cases, register/memory sources, and 32/64-bit widths.
- Integration/risk/study notes: part of a family of near-identical BMI unary tests; good study note is that only EVEX opcode payload differs across `blsi`/`blsmsk`/`blsr`.
