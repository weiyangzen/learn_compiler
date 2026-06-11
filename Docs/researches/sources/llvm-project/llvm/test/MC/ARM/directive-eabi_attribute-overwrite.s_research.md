# Research: sources/llvm-project/llvm/test/MC/ARM/directive-eabi_attribute-overwrite.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-eabi_attribute-overwrite.s`
Purpose: ensures later `.eabi_attribute Tag_compatibility` state is represented correctly in the object. Important input is `Tag_compatibility, 1, "aeabi"`; integration is attribute storage/overwrite behavior; risk is that only one overwrite-sensitive tag is exercised.
