# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv7a.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv7a.s`
Purpose: ensures alias `.arch armv7a` canonicalizes to `.arch armv7-a`. Important outputs mirror the `armv7-a` file: application profile plus ARM/Thumb-2 permission; integration is alias normalization; risk is duplication except for alias parsing.
