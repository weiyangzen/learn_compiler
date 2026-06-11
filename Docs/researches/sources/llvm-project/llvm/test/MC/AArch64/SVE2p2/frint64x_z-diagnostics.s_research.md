# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint64x_z-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint64x_z-diagnostics.s`
Diagnostic counterpart for `/z` `frint64x`, reintroducing movprfx-unpredictable checks alongside width and predicate validation. It makes the `/m` vs `/z` behavioral split explicit.
