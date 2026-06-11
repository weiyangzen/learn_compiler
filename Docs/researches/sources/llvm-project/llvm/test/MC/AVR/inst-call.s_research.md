# Research: sources/llvm-project/llvm/test/MC/AVR/inst-call.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-call.s`
Purpose: tests long `call` encoding under `-mattr=jmpcall`, including positive, negative, zero, and symbolic targets with `R_AVR_CALL`. Important symbol `r25:` is deliberately reused as a label name to show symbol references parse independently from register names. Risk: symbolic target rendering in disassembly can be non-obvious because addresses are word-oriented.
