# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8r-unsupported-sysreg.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8r-unsupported-sysreg.s`
Checks that virtualization-translation sysregs `TTBR0_EL2`, `VTTBR_EL2`, and `VSTTBR_EL2` assemble on `+v8a` but are rejected as unreadable/unwritable on `+v8r`. It is a clean profile-filtering regression for system register availability.
