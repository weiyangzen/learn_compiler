# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/relocation-implicit-symbol-index.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/relocation-implicit-symbol-index.yaml`
- Purpose: shows omitted relocation `Symbol` defaults to symbol index `0`.
- Risk: yaml2obj does not reject relocation types that semantically “should” reference a nonzero symbol, so malformed but encodable relocations are permitted.
