# Research: sources/llvm-project/llvm/test/MC/Hexagon/multiple_errs.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/multiple_errs.s`
Ensures MC emits multiple independent packet errors from one bad packet. The packet both writes `r0` twice under the same predicate sense and includes solo-only `trap0(#15)`, so expected diagnostics cover register double-write and `isSolo`; it integrates as diagnostic completeness coverage. Risk is message wording brittleness.
