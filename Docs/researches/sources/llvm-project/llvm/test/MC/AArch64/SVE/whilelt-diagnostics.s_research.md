# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/whilelt-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/whilelt-diagnostics.s`
Negative test for `whilelt` operand typing, rejecting `sp` and mixed `x`/`w` sources. It is minimal but important because these while instructions share parsing machinery and can regress together.
