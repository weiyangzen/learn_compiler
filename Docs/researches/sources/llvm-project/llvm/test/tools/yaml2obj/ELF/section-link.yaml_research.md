# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/section-link.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/section-link.yaml`
- Purpose: generic `Link` field handling plus `SHT_GROUP` defaults.
- Rules: named `Link` targets must exist, `SHT_GROUP` defaults to `.symtab` if present and `0` otherwise, and arbitrary numeric link values are allowed.
