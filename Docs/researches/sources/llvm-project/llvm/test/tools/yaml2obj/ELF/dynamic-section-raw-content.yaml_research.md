# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/dynamic-section-raw-content.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/dynamic-section-raw-content.yaml`
- Purpose: covers raw `.dynamic` payload construction through `Content` and/or `Size`, without structured dynamic entries.
- Rules: `Entries` cannot be mixed with `Content` or `Size`; absent all three keys yields an empty `SHT_DYNAMIC` section.
