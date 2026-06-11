# Research: sources/llvm-project/llvm/test/tools/yaml2obj/XCOFF/long-symbol-name.yaml

Source group: `group-007195-52126f867ddc`
Grouped report: `Docs/researches/groups/group-007195-52126f867ddc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/XCOFF/long-symbol-name.yaml`
Purpose: ensures long XCOFF32 symbol names spill into the string table while short names stay inline. Dependency is `llvm-readobj --symbols --string-table`; study note: this isolates string-table threshold behavior.
