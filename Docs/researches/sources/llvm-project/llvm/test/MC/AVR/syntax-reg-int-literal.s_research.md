# Research: sources/llvm-project/llvm/test/MC/AVR/syntax-reg-int-literal.s

Source group: `group-006911-5f71230b9990`
Grouped report: `Docs/researches/groups/group-006911-5f71230b9990_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/syntax-reg-int-literal.s`
Verifies integer literals can stand in for register operands (`add 0, 15` etc.) and are normalized to `rN`. Risk is parser ambiguity between immediates and register numbers; this file asserts register-number interpretation in register-operand positions.
