# Research: sources/llvm-project/llvm/test/MC/Hexagon/registers_readonly.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/registers_readonly.s`
Negative test for writes to read-only `PC` via both `pc` and `c9` spellings. It uses `-mv5` and checks line-specific diagnostics, integrating as register semantic enforcement coverage. Risk is tied to alias handling: both names must stay equally protected.
