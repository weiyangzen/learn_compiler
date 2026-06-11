# Research: sources/perfetto/src/trace_processor/perfetto_sql/parser/function_util.h

Source group: `group-007522-a7e9975f8977`
Grouped report: `Docs/researches/groups/group-007522-a7e9975f8977_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/parser/function_util.h`
- Purpose: declarations for function parsing/binding helpers.
- Important symbols: `FunctionPrototype` with equality operators and serialized form; function declarations for parse/bind/status helpers.
- Dependencies: SQLite C API, Perfetto status/string view, `sql_argument`.
- Integration role: small shared interface between parser and execution layers.
- Risks/study notes: API exposes SQLite handle types directly, so callers stay coupled to SQLite-level execution.
