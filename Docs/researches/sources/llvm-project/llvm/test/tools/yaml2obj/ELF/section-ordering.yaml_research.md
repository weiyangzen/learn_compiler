# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/section-ordering.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/section-ordering.yaml`
- Purpose: regression that explicitly listed implicit sections keep the user-specified order inside `Sections`.
- Integration role: this isolates ordering semantics from other implicit-section defaults.
