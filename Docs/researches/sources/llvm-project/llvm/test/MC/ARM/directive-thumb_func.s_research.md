# Research: sources/llvm-project/llvm/test/MC/ARM/directive-thumb_func.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-thumb_func.s`
Purpose: validates `.thumb_func` syntax differences across EABI and Darwin. Important symbols are label `no_suffix`, rejected `.thumb_func suffix` under EABI, and implicit success on Mach-O; integration is target-object-format-specific directive parsing; risk is that it checks syntax only, not symbol-value effects.
