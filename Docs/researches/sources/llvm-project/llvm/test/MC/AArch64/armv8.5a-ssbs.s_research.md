# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-ssbs.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-ssbs.s`
Positive test for Speculative Store Bypass Safe controls. It covers `mrs x2, SSBS`, `msr SSBS, x3`, and `msr SSBS, #1`, checks multiple CPUs that should imply the feature, and verifies failures with `-ssbs`. Study note: this exercises both sysreg and pstate-immediate encodings for the same logical control.
