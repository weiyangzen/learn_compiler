# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/div.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/div.s`
Purpose: covers signed and unsigned LASX integer divide instructions `xvdiv.*` and `xvdiv.*u`. Role: regression for arithmetic opcode table entries across all major lane widths. Risk/study note: this is purely MC-layer checking; division edge semantics are not executed.
