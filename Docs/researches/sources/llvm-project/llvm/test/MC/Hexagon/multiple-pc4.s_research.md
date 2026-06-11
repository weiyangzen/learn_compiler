# Research: sources/llvm-project/llvm/test/MC/Hexagon/multiple-pc4.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/multiple-pc4.s`
Negative/positive checker test for multiple predicate/control register writes in a packet. Important cases are `p0` plus `p3:0` or `c4` writes causing errors, while standalone `p3:0` and duplicate writes to the same predicate are accepted; it targets Hexagon packet constraint logic. Risk is readability because expectations use partial `rror:` matches; study as a precise legality matrix for predicate/control writes.
