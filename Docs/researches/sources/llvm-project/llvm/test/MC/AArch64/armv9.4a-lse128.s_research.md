# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.4a-lse128.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.4a-lse128.s`
Positive FEAT_LSE128 coverage for pairwise `ldclrp*`, `ldsetp*`, and `swpp*` on both general registers and `sp` addressing, with full acquire/release suffix matrix. The test integrates parser, encoder, objdump decode, and no-feature rejection; risk is operand-order confusion because these mnemonics resemble classic LSE forms but use two 64-bit value registers.
