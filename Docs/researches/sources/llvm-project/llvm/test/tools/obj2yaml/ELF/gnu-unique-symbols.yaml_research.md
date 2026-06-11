# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/gnu-unique-symbols.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/gnu-unique-symbols.yaml`
Purpose: checks GNU-specific symbol binding decoding for `STB_GNU_UNIQUE`. Integration role is small but ABI-relevant: symbol binding must survive round-trip only when `OSABI: ELFOSABI_GNU` is present.
