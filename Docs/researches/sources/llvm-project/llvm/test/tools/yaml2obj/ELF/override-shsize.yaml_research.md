# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/override-shsize.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/override-shsize.yaml`
- Purpose: validates `ShSize` header overrides, including cases where `sh_size` diverges from actual emitted bytes and where overlaps become representable.
- Risks: `Size` still controls written byte count, while `ShSize` only changes header metadata; consumers may therefore see overlapping or misleading section extents.
