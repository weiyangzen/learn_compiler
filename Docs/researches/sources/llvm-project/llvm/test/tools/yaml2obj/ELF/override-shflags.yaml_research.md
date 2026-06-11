# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/override-shflags.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/override-shflags.yaml`
- Purpose: covers raw `ShFlags` overrides for both implicit and ordinary sections.
- Rules: `ShFlags` exists to bypass normal flag validation and therefore cannot be combined with symbolic `Flags`.
