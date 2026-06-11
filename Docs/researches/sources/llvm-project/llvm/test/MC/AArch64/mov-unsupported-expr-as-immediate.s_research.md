# Research: sources/llvm-project/llvm/test/MC/AArch64/mov-unsupported-expr-as-immediate.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/mov-unsupported-expr-as-immediate.s`
Purpose: negative tests for unsupported `mov` expression forms. It forces label differences out of range and rejects a raw label as an invalid `movz/movk` fixup; integration is the `mov` pseudo/immediate fixer, with risk in accidentally treating labels as absolute constants.
