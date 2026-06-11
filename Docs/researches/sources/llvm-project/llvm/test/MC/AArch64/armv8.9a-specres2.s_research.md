# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-specres2.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-specres2.s`
Full FEAT_SPECRES2 regression for `cosp rctx, x0` and its raw `sys #3, c7, c3, #6, x0` alias, including encode/decode and feature gating. Integration-wise it ties mnemonic aliasing to the generic `sys` decoder; risk is mismatch between special mnemonic printing and raw system instruction fallback.
