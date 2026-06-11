# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/sht-symtab-shndx.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/sht-symtab-shndx.yaml`
Purpose: covers `SHT_SYMTAB_SHNDX` decoding for extended section indices, including valid cases for both `.symtab` and `.dynsym` linkage plus multiple structural error conditions. Important fields are `Entries`, `Link`, and symbol `Index: SHN_XINDEX`; risk is table-length/link validation and correctly pairing one shndx table to the right symbol table.
