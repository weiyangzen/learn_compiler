# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.4a-lse128-diagnostics.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.4a-lse128-diagnostics.s`
Negative validation for FEAT_LSE128 pair ops, rejecting illegal `xzr` usage in `ldclrpl`, `ldsetpl`, and `swppl`. This complements the positive file by pinning non-encodable operand combinations.
