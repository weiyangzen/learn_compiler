# Research: sources/llvm-project/llvm/test/Instrumentation/Instrumentor/bad_rt_config.json

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/bad_rt_config.json`
Purpose: negative fixture for runtime-stub configuration, using `runtime_stubs_file="."` plus a rich load/store schema. Important symbols are the many parameter flags like `pointer.replace`, `value.replace`, and metadata fields, which together approximate a full config while making the runtime stub path suspicious. Dependencies/integration: parser/validator test input. Risks/study notes: because most fields are valid, failures should point at runtime-stub path handling rather than shape parsing.
