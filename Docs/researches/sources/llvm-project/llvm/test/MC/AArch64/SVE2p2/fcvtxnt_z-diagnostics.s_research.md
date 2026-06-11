# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtxnt_z-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtxnt_z-diagnostics.s`
Negative counterpart for `fcvtxnt`, focusing on bad widths, restricted predicates, and movprfx unpredictability. It makes explicit that many superficially similar width pairings are rejected even when source and destination are both floating-point vectors.
