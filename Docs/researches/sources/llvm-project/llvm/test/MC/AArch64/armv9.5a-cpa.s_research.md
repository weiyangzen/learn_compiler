# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-cpa.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-cpa.s`
Regression for FEAT_CPA arithmetic ops: `addpt`, `subpt`, `maddpt`, and `msubpt`, including optional `lsl #0/#7` and `sp` destinations. It is a straightforward feature-gated encoding test with the main study note that `lsl #0` canonicalizes away in printed assembly.
