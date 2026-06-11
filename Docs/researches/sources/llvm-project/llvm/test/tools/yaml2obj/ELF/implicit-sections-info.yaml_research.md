# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/implicit-sections-info.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/implicit-sections-info.yaml`
- Purpose: checks default and explicit `sh_info` behavior for implicit symbol/string table sections.
- Important symbols/configuration: `.symtab` info becomes first non-local symbol index, `.dynsym` info becomes first non-local dynsym index, string tables default to `0`, and explicit `Info` overrides suppress those derived values.
