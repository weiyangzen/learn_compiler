# Research: sources/llvm-project/llvm/test/MC/Hexagon/test.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/test.s`
Very small smoke test that `llvm-mc` accepts a mixed HVX/scalar packet on `hexagonv60`. Important content is simply `vmem` store plus scalar `memw` load in one packet; it integrates as a compile-only acceptance test. Risk is low, but it is useful as a minimal parser sanity check.
