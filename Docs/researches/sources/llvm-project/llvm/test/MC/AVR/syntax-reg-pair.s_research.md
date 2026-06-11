# Research: sources/llvm-project/llvm/test/MC/AVR/syntax-reg-pair.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/syntax-reg-pair.s`
Tests pair syntax normalization for `sbiw`, allowing `r25:r24` and `r27:r26` to canonicalize to base even register. It covers parser sugar for register pairs under `-mattr=addsubiw`.
