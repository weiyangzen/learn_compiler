# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv5t.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv5t.s`
Purpose: ensures `.arch armv5t` emits the expected Thumb-1 capability in attributes. Important symbols are the `.arch` directive and checks for `CPU_name=5T` and `THUMB_ISA_use=Thumb-1`; integration is EABI metadata generation; risk is no behavioral instruction validation.
