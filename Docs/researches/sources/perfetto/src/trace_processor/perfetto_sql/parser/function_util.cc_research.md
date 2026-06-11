# Research: sources/perfetto/src/trace_processor/perfetto_sql/parser/function_util.cc

Source group: `group-007522-a7e9975f8977`
Grouped report: `Docs/researches/groups/group-007522-a7e9975f8977_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/parser/function_util.cc`
- Purpose: helper utilities for Perfetto SQL function prototype parsing and SQLite argument binding/error normalization.
- Important symbols: `FunctionPrototype::ToString`; `ParseFunctionName`; `ParsePrototype`; `SqliteRetToStatus`; `MaybeBindArgument`; `MaybeBindIntArgument`.
- Dependencies: `sql_argument` parsing/validation, SQLite C API, Perfetto status helpers.
- Integration role: used by parser/runtime code that defines or executes `CREATE PERFETTO FUNCTION` bodies with named bind parameters.
- Risks/study notes: prototype parsing is deliberately simple string parsing around `(` and `)`; it validates alphanumeric function names but delegates full argument grammar to `sql_argument`; unused bind parameters are silently ignored by design.
