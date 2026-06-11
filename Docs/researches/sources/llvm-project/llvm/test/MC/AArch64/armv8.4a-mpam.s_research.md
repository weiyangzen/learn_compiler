# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-mpam.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-mpam.s`
System-register encoding test for MPAM extension registers accessed via `msr`/`mrs`. It enumerates multiple EL-specific registers such as `MPAM0_EL1`, `MPAMVPM*_EL2`, and `MPAMIDR_EL1`, validating their encodings under `+v8.4a`. The test integrates with the sysreg name table; risk is incomplete negative coverage despite the `not llvm-mc` RUN line.
