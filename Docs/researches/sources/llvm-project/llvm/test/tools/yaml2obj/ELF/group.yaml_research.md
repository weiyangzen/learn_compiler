# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/group.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/group.yaml`
- Purpose: generic `SHT_GROUP` content construction tests using raw `Content`, `Size`, or structured `Members`.
- Rules: `Members` is mutually exclusive with `Content`/`Size`, default `EntrySize` is `4`, and explicit `EntSize` overrides are allowed.
