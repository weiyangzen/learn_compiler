# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/sections-info.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/sections-info.yaml`
Purpose: regression test for suppressing `Info` when zero and emitting it when non-zero on ordinary sections. Important sections are `.foo` versus `.bar`; risk is noisy/default YAML.
