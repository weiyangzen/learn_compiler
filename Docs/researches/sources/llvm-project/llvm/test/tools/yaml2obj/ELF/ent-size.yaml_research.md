# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/ent-size.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/ent-size.yaml`
- Purpose: verifies explicit `EntSize` passthrough on ordinary `PROGBITS` and `SHT_DYNAMIC` sections.
- Study note: yaml2obj does not force ABI-derived entry sizes when the test explicitly sets them, even to `0` for `.mydynamic`.
