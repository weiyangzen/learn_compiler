# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.6a-simd-matmul-error.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.6a-simd-matmul-error.s`
Negative test for integer matrix-multiply and mixed signedness dot-product validation. It rejects illegal vector widths for `smmla/usdot/sudot`, nonexistent mnemonic `summla`, out-of-range lane indices, and mismatched arrangement specifiers. This hardens operand-shape checking for FEAT_I8MM.
