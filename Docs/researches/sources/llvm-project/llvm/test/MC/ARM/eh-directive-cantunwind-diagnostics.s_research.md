# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-cantunwind-diagnostics.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-cantunwind-diagnostics.s`
Purpose: validates conflict diagnostics around `.cantunwind`, `.personality`, `.handlerdata`, and missing `.fnstart`. Important symbols are `func1`-`func5`; integration is EH directive state-machine validation with note backreferences; risk is exact-note ordering dependence.
