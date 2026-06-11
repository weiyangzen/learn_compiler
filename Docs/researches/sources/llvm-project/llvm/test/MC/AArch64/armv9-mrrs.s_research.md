# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9-mrrs.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9-mrrs.s`
Positive `mrrs` coverage for 128-bit sysreg reads into register pairs, including `TTBR0/1_EL1`, `PAR_EL1`, `RCWSMASK_EL1`, `RCWMASK_EL1`, `TTBR0/1_EL2`, and many pair encodings for `VTTBR_EL2`. Its integration role is validating paired-register operand encoding and printer stability across many even/odd pairs.
