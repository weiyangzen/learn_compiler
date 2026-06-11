# Research: sources/llvm-project/llvm/test/MC/Hexagon/instructions/xtype_bit.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/xtype_bit.s`
Regression test for Hexagon XTYPE/BIT instruction encoding/printing. Key symbols are count/bitfield ops like `clb`, `normamt`, `extract[u]`, `insert`, `brev`, `setbit/clrbit/togglebit`, `bitsplit`, and `tableidx*`; it depends on the same MC + objdump + FileCheck pipeline and validates both immediate and register forms. Risk is that dense opcode tables are easy to extend incompletely; study by separating count, extract/insert, bit-twiddling, and table-index subgroups.
