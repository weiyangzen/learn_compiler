# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-multiple-offsets.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-multiple-offsets.s`
Purpose: explores interactions among `.setfp`, `.pad`, and `.save` in multiple orders to verify correct frame/stack offset reconstruction. Important symbols are `func1`-`func5`; integration is EHABI unwind state composition across nontrivial prologue shapes; risk is that byte expectations are hard to interpret without the EHABI spec, but this file is excellent for studying ordering semantics.
