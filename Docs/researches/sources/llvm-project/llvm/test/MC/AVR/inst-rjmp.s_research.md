# Research: sources/llvm-project/llvm/test/MC/AVR/inst-rjmp.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-rjmp.s`
Large relative-jump test suite for forward/backward/self references, explicit labels, zero displacement, and near-maximum range. It heavily exercises `R_AVR_13_PCREL` relocation semantics and label accounting; study note is that many cases disassemble as placeholder `rjmp .-2` until relocation is applied.
