# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/aliased-symbols.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/aliased-symbols.s`
Purpose: symbol table test for ARM Mach-O aliases, including aliases to defined symbols, undefined symbols, and temporary labels. Important cases are `alias_to_early`, `alias_to_late`, `alias_to_local`, `extern_test`, and `var1 = var2`; the checks distinguish resolvable aliases from Mach-O indirect symbols (`N_INDR`). Risk: alias canonicalization changes can easily break symbol kinds, flags, or value resolution.
