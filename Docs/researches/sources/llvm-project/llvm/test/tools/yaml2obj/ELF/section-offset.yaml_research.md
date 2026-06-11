# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/section-offset.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/section-offset.yaml`
- Purpose: demonstrates `Offset` as a real file-layout control distinct from `AddressAlign`, and shows its interaction with `ShOffset`.
- Risks: `Offset` cannot go backward, it affects subsequent section placement and section-header-table position, while `ShOffset` only changes reported metadata.
