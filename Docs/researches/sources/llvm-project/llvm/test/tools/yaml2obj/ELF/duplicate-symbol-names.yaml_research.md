# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/duplicate-symbol-names.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/duplicate-symbol-names.yaml`
- Purpose: same suffix/disambiguation model as duplicate sections, but for symbols and relocation lookup.
- Important behavior: exact duplicate symbol names error, suffixed variants are legal and relocations resolve them correctly; this matters for tests that need repeated visible names but distinct symbol-table entries.
