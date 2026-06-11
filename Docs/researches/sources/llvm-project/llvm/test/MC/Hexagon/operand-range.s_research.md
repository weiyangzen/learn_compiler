# Research: sources/llvm-project/llvm/test/MC/Hexagon/operand-range.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/operand-range.s`
Negative range test for `mpyi` immediates that should require extension and are therefore invalid in the chosen form. It checks both `-256` and `256` via stderr `FileCheck`, integrating as operand-bound enforcement coverage. Risk is narrow scope but high signal for signed immediate range limits.
