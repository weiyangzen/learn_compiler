# Research: sources/llvm-project/llvm/test/MC/Hexagon/store-GPRel.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/store-GPRel.s`
Encoding and pretty-print test for GP-relative stores, including `.new` store forms and implicit bare-immediate spellings. Key coverage spans `memb/memh/memw/memd`, explicit `gp+#...`, and packets where a producing add feeds a `.new` store; it integrates as GP-relative store parser/encoder coverage. Risk is normalization dependence between explicit and implicit address syntax.
