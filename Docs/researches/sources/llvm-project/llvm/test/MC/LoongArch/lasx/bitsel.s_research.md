# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/bitsel.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/bitsel.s`
Purpose: verifies the four-operand vector bit-select instruction `xvbitsel.v`. Role: guards parsing and printing of a nontrivial operand-count LASX opcode. Risk/study note: single-sample coverage only; operand aliasing or register-class errors are not exercised.
