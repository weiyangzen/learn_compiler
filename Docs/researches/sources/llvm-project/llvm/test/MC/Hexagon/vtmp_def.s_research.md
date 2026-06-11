# Research: sources/llvm-project/llvm/test/MC/Hexagon/vtmp_def.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/vtmp_def.s`
Negative test asserting `VTMP` cannot be defined twice in one packet via two `vgather` ops. It integrates as special-register packet checker coverage. Risk is low and the failure mode is explicit.
