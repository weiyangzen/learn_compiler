# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-fnstart-diagnostics.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-fnstart-diagnostics.s`
Purpose: checks nested/overlapping `.fnstart` directives diagnose and point to the earlier start. Important symbols are `func1` and `func2`; integration is unwind-function scope tracking; risk is narrow but essential for state consistency.
