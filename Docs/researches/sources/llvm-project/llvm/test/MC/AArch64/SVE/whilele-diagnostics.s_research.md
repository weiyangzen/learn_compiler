# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/whilele-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/whilele-diagnostics.s`
Negative test for `whilele` scalar operand typing. It ensures both source scalars are consistently `x` or `w` registers and rejects `sp`/mixed-width combinations, guarding the parser’s tied register-class rules for while-generating predicates.
