# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvt_z-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvt_z-diagnostics.s`
Negative test for predicated `fcvt`, covering bad operands, invalid width pairs, restricted predicate range, and forbidden `movprfx` adjacency. It is the main semantic checker for multiple widening/narrowing floating-point conversions exposed in the positive file.
