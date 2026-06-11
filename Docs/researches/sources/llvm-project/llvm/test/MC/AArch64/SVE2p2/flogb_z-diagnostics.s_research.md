# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/flogb_z-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/flogb_z-diagnostics.s`
Negative test for `flogb`, verifying allowed element widths, restricted predicates, and movprfx incompatibility. It is structurally identical to many unary `/z` FP diagnostics, which is useful when studying the common parser rules.
