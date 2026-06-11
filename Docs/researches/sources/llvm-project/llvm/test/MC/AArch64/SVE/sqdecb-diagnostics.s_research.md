# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdecb-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sqdecb-diagnostics.s`
Negative test for `sqdecb`; it validates destination register classes (`x` only for scalar result), optional paired `w` operand matching the destination, `mul #imm` range `[1,16]`, and predicate-pattern validation. It documents the unusual pattern/immediate syntax shared by the scalar/vector increment-decrement family.
