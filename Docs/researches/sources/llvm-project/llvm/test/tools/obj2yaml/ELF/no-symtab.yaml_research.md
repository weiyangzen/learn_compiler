# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/no-symtab.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/no-symtab.yaml`
Purpose: documents when obj2yaml emits `Symbols`/`DynamicSymbols`: absent for no symbol table, present for a valid empty table, and suppressed again for non-conforming zero-sized tables lacking a null entry. This is an integration boundary test between implicit section materialization and high-level symbol blocks.
