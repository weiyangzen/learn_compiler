# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/override-shtype.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/override-shtype.yaml`
- Purpose: shows `ShType` can replace the on-disk section-header type while yaml2obj still accepts the YAML schema for the original semantic `Type`.
- Integration role: the `SHT_GNU_verneed` payload is serialized from `Dependencies`, then presented in the header as `SHT_PROGBITS`, which is useful for malformed-header tests.
