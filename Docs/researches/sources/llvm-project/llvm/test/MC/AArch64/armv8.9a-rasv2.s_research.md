# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-rasv2.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-rasv2.s`
Positive counterpart for FEAT_RASv2, checking `mrs x0, ERXGSR_EL1` under `+rasv2`, `+v8.9a`, and `+v9.4a`, while a plain target must reject it as unreadable. This is a focused gatekeeping test for read-only sysreg exposure.
