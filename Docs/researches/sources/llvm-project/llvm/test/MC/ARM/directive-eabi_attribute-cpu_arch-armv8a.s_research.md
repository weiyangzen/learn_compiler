# Research: sources/llvm-project/llvm/test/MC/ARM/directive-eabi_attribute-cpu_arch-armv8a.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-eabi_attribute-cpu_arch-armv8a.s`
Purpose: validates that numeric `Tag_CPU_arch, 14` prints and decodes as `ARM v8-A`. Important dependency is both asm pretty-print and object attribute decode; integration is EABI enum mapping; risk is a single enum slot.
