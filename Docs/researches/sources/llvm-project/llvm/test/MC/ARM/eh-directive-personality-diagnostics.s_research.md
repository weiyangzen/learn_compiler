# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-personality-diagnostics.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-personality-diagnostics.s`
Purpose: validates `.personality` ordering constraints relative to `.fnstart` and `.handlerdata`. Important symbols are `func1` and `func2`; integration is EH directive state validation; risk is narrow.
