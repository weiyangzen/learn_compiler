# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9-msrr.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9-msrr.s`
Positive `msrr` suite for writing 128-bit sysregs from register pairs, on the same register set used by `mrrs` and with many pair-number permutations for `VTTBR_EL2`. Main study note: the file is symmetric with `armv9-mrrs.s`, so together they pin both directions of the 128-bit sysreg ABI.
