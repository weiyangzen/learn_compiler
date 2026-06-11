# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv7m.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch-armv7m.s`
Purpose: alias test for `.arch armv7m`, canonicalizing to `.arch armv7-m`. Important outputs are microcontroller profile and Thumb-2 capability; integration is alias parsing; risk is duplicate semantics versus the non-alias form.
