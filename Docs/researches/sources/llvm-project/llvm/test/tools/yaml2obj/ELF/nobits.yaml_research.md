# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/nobits.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/nobits.yaml`
- Purpose: documents `SHT_NOBITS` section handling.
- Rules: `Size` alone or no payload keys are valid, but `Content` is forbidden because `NOBITS` sections reserve logical size without file bytes.
