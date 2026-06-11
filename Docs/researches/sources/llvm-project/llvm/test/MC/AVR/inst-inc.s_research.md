# Research: sources/llvm-project/llvm/test/MC/AVR/inst-inc.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-inc.s`
Checks `inc` encoding over representative registers including `r0` and `r31`. It is a pure encoder/disassembler sanity test for unary register op patterns, with low integration risk except register-bit placement regressions.
