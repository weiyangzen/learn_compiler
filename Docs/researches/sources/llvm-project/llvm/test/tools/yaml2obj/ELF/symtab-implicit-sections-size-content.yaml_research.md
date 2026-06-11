# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/symtab-implicit-sections-size-content.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/symtab-implicit-sections-size-content.yaml`
Purpose: covers `.symtab` custom `Size`/`Content` handling and the prohibition on mixing generated symbols with raw section bytes. Integration is `llvm-readelf`/`llvm-readobj`; risks/study points are that raw `.symtab` bytes still get default metadata like `Link`, `Info`, and `EntrySize`, but symbol generation becomes mutually exclusive with `Size` or `Content`.
