# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/relocation-explicit-symbol-index.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/relocation-explicit-symbol-index.yaml`
- Purpose: proves a relocation’s `Symbol` can be given directly as a numeric symbol-table index.
- Integration role: uses a hex dump because standard readers reject invalid indices, so this file is about raw relocation record encoding rather than semantic validity.
