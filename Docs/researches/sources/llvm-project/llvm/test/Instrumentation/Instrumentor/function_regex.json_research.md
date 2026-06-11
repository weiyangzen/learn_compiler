# Research: sources/llvm-project/llvm/test/Instrumentation/Instrumentor/function_regex.json

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/function_regex.json`
Purpose: config fixture for selective instrumentation by function name. Important config sets `function_regex="foo|baz"` while enabling the same compact pre/post load/store hooks as `counters_config.json`. Dependencies/integration: parser/runtime-selection tests. Risks/study notes: useful to compare with `bad_function_regex.json` and multi-config cases.
