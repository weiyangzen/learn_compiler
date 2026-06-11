# Research: sources/llvm-project/llvm/test/MC/X86/apx/blsi-att.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/blsi-att.s`
- Purpose: AT&T encoding test for APX `blsi`.
- Important details: covers `{nf}`/`{evex}` decorated classic register and memory forms and extended-register APX forms for 32/64-bit widths; negative i386 path expects `ERROR-COUNT-12`.
- Integration/risk/study notes: this is unary-source, single-destination BMI coverage with APX register-file expansion; the main edge is memory-source encoding with EVEX/APX addressing.
