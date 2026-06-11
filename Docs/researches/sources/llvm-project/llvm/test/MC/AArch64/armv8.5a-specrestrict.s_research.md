# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-specrestrict.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-specrestrict.s`
System-register coverage for FEAT_SPECRES-like context state: `ID_PFR2_EL1` and `SCXTNUM_EL{0,1,2,3,12}`. It checks readable/writable access and exact encodings under `+specrestrict` or `+v8.5a`, and verifies sysreg lookup failures otherwise. Integration role is sysreg namespace expansion plus feature gating.
