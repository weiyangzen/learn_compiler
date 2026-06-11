# Research: sources/llvm-project/llvm/test/MC/Hexagon/vpred_defs.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/vpred_defs.s`
Checks that multiple vector predicate definitions plus a `vgather`/`VTMP.new` consumer packet do not trigger false multiple-definition errors. It integrates as packet checker coverage for Q-register defs and VTMP producer/consumer flow. Risk is diagnostic-only, but this is an important non-regression for HVX packet legality.
