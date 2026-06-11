# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-save-diagnostics.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-save-diagnostics.s`
Purpose: checks `.save` must follow `.fnstart` and precede `.handlerdata`. Important symbols are `func1` and `func2`; integration is EH directive ordering and `.save/.vsave` shared diagnostics; risk is small scope.
