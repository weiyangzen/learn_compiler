# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/dynsymtab-implicit-sections-size-content.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/dynsymtab-implicit-sections-size-content.yaml`
- Purpose: covers the implicit dynamic symbol table section when `DynamicSymbols` exist, versus raw custom `.dynsym` contents when they do not.
- Rules: `.dynsym` cannot use `Size` or `Content` together with `DynamicSymbols`; without symbols, raw `Content`/`Size` are allowed and zero-padding behavior matches ordinary sections.
