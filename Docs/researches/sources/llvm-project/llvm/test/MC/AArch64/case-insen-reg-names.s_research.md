# Research: sources/llvm-project/llvm/test/MC/AArch64/case-insen-reg-names.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/case-insen-reg-names.s`
Purpose: proves register names in vector operands are case-insensitive. It uses `fadd` with `v`/`V` mixes and checks identical encoding, integrating with operand parsing; the risk is lexer normalization regressions that affect only some register classes.
