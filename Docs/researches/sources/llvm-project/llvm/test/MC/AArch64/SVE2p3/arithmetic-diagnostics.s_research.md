# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/arithmetic-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p3/arithmetic-diagnostics.s`
Negative SVE2p3 arithmetic coverage for `addqp`, `addsubp`, `sabal`, `uabal`, and merge-predicated `subp`. It validates width lattices, restricted predicate use on `subp`, destination/source register aliasing (`operand must match destination register`), and movprfx hazards for `addqp`/`addsubp`; as a study file, it is the first visible SVE2p3 parser contract in this prompt and shows the same exact-diagnostic style used throughout earlier SVE2p1/p2 tests.
