# Research: sources/perfetto/src/trace_processor/plugins/create_view_function/create_view_function.cc

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/create_view_function/create_view_function.cc`
Implements `create_view_function`, validating three text args and rewriting them into `CREATE OR REPLACE PERFETTO FUNCTION ... RETURNS TABLE(...) AS ...;` executed through `PerfettoSqlConnection`. Important details are `ParseFunctionName`, `kSqlTemplate`, and direct SQL execution; study note: `function_name_str` is parsed but unused, so parsing currently serves validation only, and correctness depends on raw SQL text composition.
