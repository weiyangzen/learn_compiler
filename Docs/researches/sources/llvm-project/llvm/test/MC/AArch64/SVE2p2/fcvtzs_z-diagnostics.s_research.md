# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtzs_z-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/fcvtzs_z-diagnostics.s`
Diagnostic file for signed FP-to-int conversion `fcvtzs`, covering invalid width selections, restricted predicates, and movprfx hazards. The visible contract is that only certain same-width or widening destination forms are legal despite the common `fcvtzs` mnemonic.
