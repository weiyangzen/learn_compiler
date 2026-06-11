# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.6a-ecv.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.6a-ecv.s`
System-register test for ECV counter scaling/offset registers: writable `CNTSCALE_EL2`, `CNTISCALE_EL2`, `CNTPOFF_EL2`, `CNTVFRQ_EL2` and readable `CNTPCTSS_EL0`, `CNTVCTSS_EL0`. It intentionally uses `not llvm-mc` because some writes should fail even with ECV enabled, and it cross-checks both successful encodings and missing-feature sysreg errors. Risk: dual success/failure behavior in one file makes it more subtle than typical MC tests.
