# Research: sources/llvm-project/llvm/test/MC/ARM/fixup-cpu-mode.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/fixup-cpu-mode.s`
Purpose: regression for PR18303 ensuring a branch fixup created in Thumb code remains Thumb-wide (`b.w`) even after a later `.code 32` switch. Important symbols are `.code 16`, `.code 32`, global `edata`, and the single `b edata`. Integration role is fragment/fixup mode preservation across later assembler state changes; risk is subtle dependence on how fixups capture ISA state.
