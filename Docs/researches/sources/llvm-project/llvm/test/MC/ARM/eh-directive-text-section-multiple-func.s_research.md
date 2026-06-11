# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-text-section-multiple-func.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-text-section-multiple-func.s`
Purpose: ensures two `.text` functions each get their own `.ARM.exidx` entry and that code does not leak into EH sections. Important symbols are `func1` and `func2`; integration is section restoration plus inline compact-model exidx generation; risk is raw-object dependence.
