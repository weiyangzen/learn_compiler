# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/reloc-sec-info.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/reloc-sec-info.yaml`
- Purpose: validates `Info` on relocation sections as either an arbitrary numeric value or a named target section.
- Risks: unknown named `Info` targets accumulate diagnostics across sections.
