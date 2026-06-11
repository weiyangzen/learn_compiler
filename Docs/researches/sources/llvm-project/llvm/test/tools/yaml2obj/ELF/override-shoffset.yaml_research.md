# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/override-shoffset.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/override-shoffset.yaml`
- Purpose: validates `ShOffset` header overrides across many section kinds.
- Study note: `ShOffset` changes only the reported `sh_offset`; it does not move payload bytes or alter file size.
