# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8/system-regs.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/system-regs.s`
Purpose: verifies recognition of new FP8-related system registers. Important symbols are `FPMR` and `ID_AA64FPFR0_EL1` in `mrs`/`msr` instructions, with exact encodings checked. Dependencies/integration: `llvm-mc` and `llvm-objdump`. Risks/study notes: no feature gating is visible here; it is straight system-register name mapping coverage.
