# Research: sources/llvm-project/llvm/test/Instrumentation/Instrumentor/test_filter_strings_config.json

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/test_filter_strings_config.json`
Purpose: string-method filter fixture on function names. Important config disables demangling and uses `filter="name.startswith(\"test_\")"` in `function_pre.function`, exposing only `name` and `id`. Dependencies/integration: tests string operations in the filter language. Risks/study notes: demangling is disabled so the filter sees raw symbol names.
