# Research: sources/llvm-project/llvm/test/MC/Hexagon/v60-misc.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/v60-misc.s`
Mixed HVX v65/v60 feature test spanning jumps, Q-register boolean ops, lookup/deal/shuff/align, scalar `rol`, cache global ops, vmux/vswap, histogram ops, and alias normalization. It depends on both scalar Hexagon and HVX parsers/disassemblers and integrates as a cross-feature regression bed. Risk is extreme heterogeneity; study it as a “miscellaneous gaps” file rather than a coherent subsystem.
