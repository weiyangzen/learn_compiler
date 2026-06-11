# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/relocation-missing-symbol.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/relocation-missing-symbol.yaml`
- Purpose: negative coverage for relocation symbol lookup in both `SHT_RELA` and `SHT_CREL`.
- Study note: the important behavior is multi-error accumulation for multiple bad relocation entries in one section.
