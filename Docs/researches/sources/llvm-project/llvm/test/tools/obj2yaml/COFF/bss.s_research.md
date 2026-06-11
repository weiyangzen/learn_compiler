# Research: sources/llvm-project/llvm/test/tools/obj2yaml/COFF/bss.s

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/COFF/bss.s`
Purpose: assembly-driven COFF round-trip test proving `.bss` section size survives `obj2yaml | yaml2obj`. Important symbols are `.bss` and `gv_bss`; it depends on `llvm-mc`, `llvm-objdump`, and the x86 Windows COFF path, and guards against a prior regression where BSS size became zero after YAML conversion.
