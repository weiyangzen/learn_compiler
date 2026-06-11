# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/program-header-nobits.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/program-header-nobits.yaml`
- Purpose: tests when `SHT_NOBITS` sections contribute to segment file size.
- Study notes: a `NOBITS` region gets file space only if some later non-`NOBITS` chunk in the same segment forces it; fills count as such chunks, behavior is per-segment, and trailing `NOBITS` in a span need not allocate file bytes.
