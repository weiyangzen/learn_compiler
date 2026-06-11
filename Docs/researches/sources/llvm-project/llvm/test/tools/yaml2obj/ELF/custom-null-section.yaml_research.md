# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/custom-null-section.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/custom-null-section.yaml`
- Purpose: special-cases explicit `SHT_NULL` definitions, including redefining the first null section’s metadata and overriding `ShOffset`/`ShSize`/`Offset`.
- Study notes: changing the first null section’s logical `Size` does not grow file data, unspecified null-section fields default to zero, multiple `SHT_NULL` sections are allowed, and bad `Link` references still diagnose normally.
