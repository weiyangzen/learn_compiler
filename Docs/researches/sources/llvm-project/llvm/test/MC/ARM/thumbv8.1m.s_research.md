# Research: sources/llvm-project/llvm/test/MC/ARM/thumbv8.1m.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumbv8.1m.s`
Purpose: huge ARMv8.1-M coverage file for low-overhead loop instructions (`bf`, `bfl`, `bfcsel`, `wls`, `dls`, `le`), FP16 `vmov.f16`, and conditional select family (`csel`, `csinc`, `csinv`, `csneg`) plus diagnostics. Important feature switches are default v8.1-M, `+fp-armv8d16sp,+fullfp16`, and `-lob`. Risk: very high; this file binds exact encoding tables, operand rules, and feature diagnostics for many new instructions.
