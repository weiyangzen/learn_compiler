# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-pad-diagnostics.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-pad-diagnostics.s`
Purpose: checks `.pad` must follow `.fnstart` and precede `.handlerdata`. Important symbols are `func1` and `func2`; integration is EH directive ordering enforcement; risk is small scope.
