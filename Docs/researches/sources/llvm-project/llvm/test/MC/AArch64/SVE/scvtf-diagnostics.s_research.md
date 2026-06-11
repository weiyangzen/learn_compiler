# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/scvtf-diagnostics.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/scvtf-diagnostics.s`
Negative test for predicated `scvtf`; it rejects unsupported source/destination width pairings and restricted predicate `p8/m`. This pins the conversion-width matrix rather than simple mnemonic presence.
