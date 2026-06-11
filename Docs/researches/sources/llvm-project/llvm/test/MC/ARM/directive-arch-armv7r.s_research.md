# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv7r.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv7r.s`
Purpose: alias test for `.arch armv7r`, canonicalizing to `.arch armv7-r`. Important checks are real-time profile plus ARM/Thumb-2 permission; integration is alias normalization; risk is mostly redundancy.
