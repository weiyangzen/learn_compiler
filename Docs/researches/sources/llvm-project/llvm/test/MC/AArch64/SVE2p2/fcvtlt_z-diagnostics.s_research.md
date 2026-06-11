# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtlt_z-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtlt_z-diagnostics.s`
Diagnostic test for `fcvtlt`, verifying only valid lane-pair widening combinations survive, with restricted-predicate enforcement and `movprfx` hazard checking. It is narrow but essential for the “lower/top half” conversion family.
