# Research: sources/llvm-project/llvm/test/MC/Hexagon/instructions/xtype_fp.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/xtype_fp.s`
Tests XTYPE/FP scalar and double floating-point instruction assembly/disassembly. Key coverage includes `sfadd/sfsub/sfmpy`, `dfcmp*`, `sfclass/dfclass`, integer/FP conversion families, `sfmake/dfmake`, reciprocal approximations, and fixup helpers like `sffixup*`; dependencies are Hexagon FP ISA support plus FileCheck byte matching. Risk is that conversions and chop/round modes are easy to regress subtly; study by classifying compare/classify, convert-to-FP, convert-from-FP, arithmetic, and helper instructions.
