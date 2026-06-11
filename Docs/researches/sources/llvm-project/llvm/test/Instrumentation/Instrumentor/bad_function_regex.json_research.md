# Research: sources/llvm-project/llvm/test/Instrumentation/Instrumentor/bad_function_regex.json

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/bad_function_regex.json`
Purpose: negative config fixture for the Instrumentor tests, specifically an invalid `function_regex`. Important config is `runtime_prefix="__instrumentor_"`, `function_regex="**!%*@*"`, and minimal pre/post load/store hooks with `id` toggles. Dependencies/integration: consumed by an Instrumentor config parser/validator test elsewhere. Risks/study notes: useful for parser-error coverage; the rest of the structure stays valid to isolate regex failure.
