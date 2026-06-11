# Research: sources/llvm-project/llvm/test/MC/Hexagon/pcrel.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/pcrel.s`
Relocation test for `add(pc, ##foo@PCREL)`. Key outputs are `R_HEX_B32_PCREL_X` and `R_HEX_6_PCREL_X`, showing split fixups for an extended PC-relative materialization; it integrates with relocation selection logic. Risk is that one instruction form represents multiple backend layers, so it is worth tracing both relocations together.
