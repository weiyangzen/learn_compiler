# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frintm_z.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frintm_z.s`
Positive MC regression for `frintm` across `.h/.s/.d` forms. It keeps the rounding-mode-specific opcode field from regressing while using the shared unary `/z` test harness.
