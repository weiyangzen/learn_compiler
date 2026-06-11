# Research: sources/perfetto/src/trace_processor/plugins/create_function/BUILD.gn

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/create_function/BUILD.gn`
Builds the `create_function` plugin behind the SQLite trace-processor flag. Dependencies show this feature is a SQL-front-end over parser/type machinery (`basic_types`, parser `function_util`, `sql_argument`) plus the SQL engine and plugin registry.
