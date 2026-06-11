# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_gotrel.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/ELF_systemz_reloc_gotrel.s`
Purpose: tests GOT-relative and PLT-relative data relocations: `R_390_GOTOFF16/32/64` and `R_390_PLTOFF16/32/64`. Symbols `test_gotoff*` and `test_pltoff*` reserve data slots and checks compare against `bar - _GLOBAL_OFFSET_TABLE_` or `stub_addr(foo) - _GLOBAL_OFFSET_TABLE_`. Dependencies are slab placement plus absolute `foo`/`bar`. Integration role: ensures non-code relative-offset fixups use the correct GOT/PLT bases.
