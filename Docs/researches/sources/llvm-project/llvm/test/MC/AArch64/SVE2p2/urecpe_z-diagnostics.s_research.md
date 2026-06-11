# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/urecpe_z-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/urecpe_z-diagnostics.s`
Negative diagnostics for unsigned reciprocal estimate `urecpe`, checking that only `.s` is legal, predicates stay in `p0..p7`, and movprfx is rejected. This is a narrow but clear semantic contract.
