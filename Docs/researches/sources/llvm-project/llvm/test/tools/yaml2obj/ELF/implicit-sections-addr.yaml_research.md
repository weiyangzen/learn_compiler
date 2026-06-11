# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/implicit-sections-addr.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/implicit-sections-addr.yaml`
- Purpose: shows that explicitly listed implicit sections (`.dynstr`, `.dynsym`, `.strtab`, `.symtab`) retain their explicit `Address` values.
- Integration role: covers address propagation for sections that yaml2obj usually synthesizes automatically.
