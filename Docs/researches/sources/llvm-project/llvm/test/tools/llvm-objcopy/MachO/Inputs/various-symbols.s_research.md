# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/various-symbols.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/various-symbols.s`
- Purpose: Small source fixture creating one local BSS symbol `_i` and one external function `_f` that references it. It models local-vs-external symbol handling in Mach-O with minimal code.
- Dependencies/integration/risk/study notes: Key directives are `.globl _f`, `_i(%rip)`, and `.zerofill __DATA,__bss,_i,4,2`. Useful for tests that need predictable symbol-class differences without extra metadata.
