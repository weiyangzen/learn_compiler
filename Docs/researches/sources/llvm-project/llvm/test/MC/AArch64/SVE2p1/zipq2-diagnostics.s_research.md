# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/zipq2-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/zipq2-diagnostics.s`
Companion negative test for `zipq2`, again focused only on invalid element-width pairings. It stabilizes parser rejection behavior but does not cover register range or feature toggling beyond `+sve2p1`.
