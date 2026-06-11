# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/entsize.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/entsize.yaml`
Purpose: documents `sh_entsize` emission policy: keep it for ordinary sections, omit it for `SHT_SYMTAB`/`SHT_DYNSYM` when it matches `sizeof(ELF_Sym)`, and hard-fail when those symbol-table entry sizes are wrong. Important fields are `.mysymtab` and `.mydynsym`; risk is silently decoding malformed symbol tables.
