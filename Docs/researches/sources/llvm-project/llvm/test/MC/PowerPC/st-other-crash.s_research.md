# Research: sources/llvm-project/llvm/test/MC/PowerPC/st-other-crash.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/st-other-crash.s`
Purpose: crash regression around symbol `st_other` handling for a COMDAT text section plus `.localentry`. Important symbol is mangled constructor `_ZN4llvm11SmallVectorIcLj0EEC2Ev`; `.section ...,"axG"...comdat` and `.localentry` should yield symbol `Other = 0x40` in `.group`. Integration role: symbol table robustness test rather than codegen. Risk/study note: the odd-looking section/symbol relationship is exactly the crash-prone corner.
