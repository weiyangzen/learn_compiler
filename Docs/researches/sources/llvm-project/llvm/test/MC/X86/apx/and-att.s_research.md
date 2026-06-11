# Research: sources/llvm-project/llvm/test/MC/X86/apx/and-att.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/and-att.s`
- Purpose: exhaustive AT&T-syntax encoding test for APX `and` forms across immediates, reg-reg, reg-mem, mem-reg, 2-operand legacy-like forms, and APX 3-operand forms.
- Important details: covers `{evex}` and `{nf}` decorators, 8/16/32/64-bit widths, 8-bit and full-width immediates, extended registers, and memory operands with scaled indexed addressing; `ERROR-COUNT-104` guards 32-bit rejection.
- Integration/risk/study notes: this is broad parser/encoder coverage for APX logical ops; the main risks are wrong EVEX pp/map bits for width, incorrect `{nf}` bit placement, or accidental loss of three-operand APX forms.
