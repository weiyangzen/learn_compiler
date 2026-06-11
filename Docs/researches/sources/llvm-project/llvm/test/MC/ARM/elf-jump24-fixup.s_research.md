# Research: sources/llvm-project/llvm/test/MC/ARM/elf-jump24-fixup.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/elf-jump24-fixup.s`
Purpose: verifies a Thumb `b.w` produces `R_ARM_THM_JUMP24`. Important symbols are thumb function `foo` and target `bar`; integration is relocation-kind selection for long Thumb branches; risk is only one branch form.
