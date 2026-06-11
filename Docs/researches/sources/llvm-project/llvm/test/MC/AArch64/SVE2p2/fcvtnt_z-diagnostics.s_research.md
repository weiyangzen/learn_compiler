# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtnt_z-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtnt_z-diagnostics.s`
Negative test for `fcvtnt`, checking invalid widths, outright invalid operand classes, restricted predicates, and `movprfx` hazards. The distinction between “invalid element width” and “invalid operand for instruction” is the main parser behavior pinned here.
