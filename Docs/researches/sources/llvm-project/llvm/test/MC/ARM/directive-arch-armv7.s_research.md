# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv7.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv7.s`
Purpose: validates generic `.arch armv7` defaults without explicit profile. Important checks are `CPU_name=7`, `CPU_arch=ARM v7`, and `THUMB_ISA_use=Thumb-2`; integration is baseline v7 attribute emission; risk is that profile ambiguity is only indirectly covered.
