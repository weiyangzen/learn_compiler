# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.8a-nmi-error.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.8a-nmi-error.s`
Negative test for FEAT_NMI controls. It validates the immediate range of `msr ALLINT, #imm`, confirms `ICC_NMIAR1_EL1` is read-only by rejecting `msr`, and ensures all related sysregs are unavailable without `+nmi`. This combines pstate-immediate validation with sysreg permission checks.
