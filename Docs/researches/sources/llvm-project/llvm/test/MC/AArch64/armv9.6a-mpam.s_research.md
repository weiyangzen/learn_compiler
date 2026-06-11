# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-mpam.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-mpam.s`
Positive FEAT_MPAM coverage for `MPAMBW*` control/status registers across EL1/EL2/EL3/EL12 and the read-only `MPAMBWIDR_EL1`. It integrates as a sysreg table regression with the paired diagnostics file ensuring access permissions are not overexposed.
