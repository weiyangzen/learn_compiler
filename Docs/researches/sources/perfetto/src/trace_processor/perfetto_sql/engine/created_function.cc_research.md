# Research: sources/perfetto/src/trace_processor/perfetto_sql/engine/created_function.cc

Source group: `group-007520-c25867705265`
Grouped report: `Docs/researches/groups/group-007520-c25867705265_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/created_function.cc`
- Purpose: implements runtime-created scalar SQL functions on top of SQLite, including argument binding, result marshaling, recursion support, and optional memoization.
- Important symbols: `ReturnSqlValue`, `EvaluateScalarStatement`, `BindArguments`, `Memoizer`, `RecursiveCallUnroller`, internal `State`, and `CreatedFunction::Step/Prepare/EnableMemoization`.
- Dependencies/integration: binds Perfetto SQL `FunctionPrototype` to prepared SQLite statements via `PerfettoSqlConnection`; integrates with metatrace, SQLite bindings, SQL argument typing, and owned SQL values.
- Risks/study notes: memoization only supports one integer arg and integer results; recursive unrolling is sophisticated two-pass logic designed to reduce stack use but increases behavioral complexity and failure surface.
