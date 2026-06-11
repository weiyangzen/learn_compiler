# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/symbol-index-invalid.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/symbol-index-invalid.yaml`
Purpose: negative test proving a symbol cannot specify both `Section` and `Index`. Integration is only `not yaml2obj`; risk/study point is that YAML schema validation rejects conflicting symbol-location sources before object emission.
