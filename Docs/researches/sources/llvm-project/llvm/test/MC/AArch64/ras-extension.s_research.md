# Research: sources/llvm-project/llvm/test/MC/AArch64/ras-extension.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/ras-extension.s`
Purpose: positive test for the RAS extension instruction/sysreg set.
Important symbols/configuration: accepted under `-mattr=+ras`, several CPUs, and `+v8r`; covers `esb`, `msr`/`mrs` for `ERRSELR_EL1`, `ERX*`, `DISR_EL1`, `VDISR_EL2`, `VSESR_EL2`, `ERRIDR_EL1`, `ERXFR_EL1`.
Dependencies/integration: exercises feature-enabled system register tables and instruction encodings across multiple CPU feature bundles.
Risks/study notes: good reference for which RAS registers are read/write vs read-only in LLVM’s AArch64 tables.
