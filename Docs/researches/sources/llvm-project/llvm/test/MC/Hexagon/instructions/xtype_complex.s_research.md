# Research: sources/llvm-project/llvm/test/MC/Hexagon/instructions/xtype_complex.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/xtype_complex.s`
Covers XTYPE/COMPLEX encodings for complex arithmetic and vector complex DSP forms. Important forms are `cmpy`, `cmpyi/r`, `vxaddsub*`, `vrcmpys`, `vcrotate`, `vconj`, and rotate/reduce variants with `:sat`, `:rnd`, `:<<1`, `:raw:{hi,lo}`; it integrates as MC regression coverage for tricky packed-DSP syntax. Risk is high semantic density in suffix combinations; study by tracking scalar complex multiply, pack/round outputs, then vector/reduce families.
