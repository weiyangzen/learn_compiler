# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-handlerdata.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-handlerdata.s`
Purpose: tests `.handlerdata` without explicit `.personality`, exercising automatic PR0/PR1 retention and extab generation. Important symbols are `func1` and `func2`, with the second using many unwind opcodes to force PR1; integration is implicit personality selection and relocation emission; risk is exact byte dependence.
