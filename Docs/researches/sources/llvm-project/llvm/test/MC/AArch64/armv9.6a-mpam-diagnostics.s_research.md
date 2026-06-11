# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-mpam-diagnostics.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-mpam-diagnostics.s`
Negative access test for MPAM bandwidth registers, rejecting `msr MPAMBWIDR_EL1, x0` because the ID register is read-only. It protects sysreg access-direction metadata.
