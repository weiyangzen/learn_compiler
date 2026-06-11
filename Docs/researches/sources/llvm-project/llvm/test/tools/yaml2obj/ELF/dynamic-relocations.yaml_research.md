# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/dynamic-relocations.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/dynamic-relocations.yaml`
- Purpose: proves relocation sections linked to `.dynsym` resolve against `DynamicSymbols`, while sections linked to `.symtab` resolve against regular `Symbols`.
- Integration role: the shared name `both` intentionally has different values in the two tables, so the file verifies symbol-table selection logic rather than just relocation emission.
