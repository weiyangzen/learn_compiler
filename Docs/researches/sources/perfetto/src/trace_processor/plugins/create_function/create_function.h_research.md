# Research: sources/perfetto/src/trace_processor/plugins/create_function/create_function.h

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/create_function/create_function.h`
Declares two SQLite scalar functions with `PerfettoSqlConnection` as user data: `create_function` with 3 args and `experimental_memoize` with 1 arg. The header documents user-facing intent and makes clear memoization is limited to Perfetto SQL functions created through `CREATE_FUNCTION`.
