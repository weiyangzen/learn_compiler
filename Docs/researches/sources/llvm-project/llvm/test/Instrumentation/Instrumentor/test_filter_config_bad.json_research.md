# Research: sources/llvm-project/llvm/test/Instrumentation/Instrumentor/test_filter_config_bad.json

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/test_filter_config_bad.json`
Purpose: negative filter fixture. Important config enables `function_pre.function` with `filter="unknown>0"`, referencing an unavailable property. Dependencies/integration: parser/semantic validation test input. Risks/study notes: isolates unknown-identifier handling in filter expressions.
