# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-spmu2-error.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.5a-spmu2-error.s`
Negative sysreg-access test confirming `SPMZR_EL0` is write-only by rejecting `mrs x0, SPMZR_EL0`. It is a pure access-permission regression.
