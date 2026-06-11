# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/symtab-shtype.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/symtab-shtype.yaml`
Purpose: regression that `.symtab` named sections need not have `SHT_SYMTAB` type and should not crash consumers during emission. Dependency is `llvm-readobj --sections`; study point: name-based implicit behavior must tolerate type mismatches.
