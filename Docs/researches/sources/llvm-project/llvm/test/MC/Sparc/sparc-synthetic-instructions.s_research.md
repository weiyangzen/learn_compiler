# Research: sources/llvm-project/llvm/test/MC/Sparc/sparc-synthetic-instructions.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-synthetic-instructions.s`
Purpose: pseudo-instruction lowering for common SPARC synthetics. It covers `cmp/tst/ret/retl/save/restore/set/not/neg/inc/dec/bit-test/set/clear/toggle/clr/mov/wr`, and the tail section highlights V8 vs V9 differences in `set` expansion around sign/boundary cases; integration role is assembler macro expansion rather than raw opcode decode.
