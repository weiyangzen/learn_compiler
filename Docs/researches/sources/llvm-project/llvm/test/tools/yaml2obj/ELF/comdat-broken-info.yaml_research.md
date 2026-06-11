# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/comdat-broken-info.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/comdat-broken-info.yaml`
- Purpose: tests `SHT_GROUP` `Info` handling in two modes: arbitrary numeric `Info` passthrough and multi-error reporting for unknown symbol names.
- Integration role: exercises group-section signature resolution and confirms diagnostics are accumulated across multiple bad sections instead of stopping after the first failure.
