# Research: sources/llvm-project/llvm/test/MC/AVR/inst-sbic.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-sbic.s`
Skip-if-bit-in-I/O-clear coverage over boundary values and symbolic `foo+1`. Important study note: symbolic port expressions become partial-bit-pattern checks in the encoder and canonical `0` in the disassembler.
