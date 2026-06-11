# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-virt.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-virt.s`
Assembler encoding test for virtualization-enhancement system registers such as `VSTCR_EL2`, `VSTTBR_EL2`, `SDER32_EL2`, and hypervisor timer registers. It accepts them only with `+v8.4a` and expects generic “expected writable system register or pstate” errors when the feature is disabled. Integration-wise this extends the AArch64 sysreg database for EL2 virtualization state.
