# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/implicit-sections.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/implicit-sections.yaml`
- Purpose: covers explicit insertion and ordering of `.dynstr`, `.dynsym`, `.symtab`, `.strtab`, `.shstrtab`, including offsets and addresses.
- Risks: explicit listing without dynamic symbols still creates empty `.dynstr`/`.dynsym`; `.symtab` is only added implicitly when a `Symbols` key exists.
