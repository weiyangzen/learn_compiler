# Research: sources/llvm-project/llvm/test/MC/ARM/armv8.1m-pacbti-error.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/armv8.1m-pacbti-error.s`
Purpose: operand-validation test for Armv8.1-M PACBTI instructions. Important symbols/config: `pac`, `aut`, `autg`, `pacg`, `bxaut`, triple `thumbv8.1m.main-arm-none-eabi`, and expected register-class messages such as “must be a register sp” or range checks on `r0..r12/r14/pc`; integration role: operand matcher diagnostics for new security instructions; study note: the file is structured by instruction family, so it doubles as a spec summary of operand constraints.
