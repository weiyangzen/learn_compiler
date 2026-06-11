# Research: sources/llvm-project/llvm/test/MC/Hexagon/register-alt-names.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/register-alt-names.s`
Printer-normalization test for alternative register names used in source. It shows `lr`, `fp`, and `sp` canonicalized to `r31`, `r30`, and `r29`, including pair syntax `lr:fp`; integration role is alias parsing/printing consistency. Risk is minimal but useful for user-facing assembly compatibility.
