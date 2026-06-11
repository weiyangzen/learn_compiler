# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/program-header-size-offset.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/program-header-size-offset.yaml`
- Purpose: covers explicit `ProgramHeaders.Offset`, `FileSize`, and `MemSize`, plus default derivation from included sections.
- Risks: explicit `Offset` for a segment with sections must be `<=` the minimum contained section offset, `ShOffset` does not participate in that validation, and `NOBITS` sections affect mem/file span calculations in segment-specific ways.
