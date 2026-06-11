# Research: sources/llvm-project/llvm/test/MC/Hexagon/instructions/xtype_mpy.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/xtype_mpy.s`
Large XTYPE/MPY coverage file for scalar, halfword, vector, reduce, polynomial, and accumulate multiply forms. Important symbols are `mpyi`, `mpy/mpyu/mpysu`, `vmpy*`, `vdmpy`, `vrmpy*`, `vtmpy`, `pmpyw`, `vpmpyh`, with many pack/round/sat/accumulate spellings; it is core MC regression coverage for one of the densest Hexagon opcode classes. Risk is combinatorial explosion and typo-prone expected encodings; study in layers: scalar low/high/full result, halfword signed/unsigned, then vector and reduce families.
