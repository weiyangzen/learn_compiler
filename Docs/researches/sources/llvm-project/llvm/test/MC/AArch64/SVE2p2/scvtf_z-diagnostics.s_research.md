# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/scvtf_z-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/scvtf_z-diagnostics.s`
Negative diagnostics for signed int-to-float `scvtf`, covering invalid width combinations, restricted predicates, and movprfx hazards. It pins the semantic conversion lattice for this mnemonic.
