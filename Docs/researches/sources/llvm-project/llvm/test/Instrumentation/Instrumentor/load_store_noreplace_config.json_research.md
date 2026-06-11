# Research: sources/llvm-project/llvm/test/Instrumentation/Instrumentor/load_store_noreplace_config.json

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/load_store_noreplace_config.json`
Purpose: variant of the load/store config where mutation paths are disabled. Important differences from `load_store_config.json` are `pointer.replace=false` and `value.replace=false`. Dependencies/integration: lets tests distinguish observation-only hooks from rewrite-capable hooks. Risks/study notes: compare directly against the replace-enabled version to see what parts of the runtime ABI are conditional.
