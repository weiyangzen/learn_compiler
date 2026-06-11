# Research: sources/llvm-project/llvm/test/MC/ARM/directive-object_arch-diagnostics.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-object_arch-diagnostics.s`
Purpose: checks parser diagnostics for `.object_arch`. Important bad inputs are `i686`, `armv4!`, and malformed comma syntax; integration is frontend validation for object-arch override; risk is wording brittleness.
