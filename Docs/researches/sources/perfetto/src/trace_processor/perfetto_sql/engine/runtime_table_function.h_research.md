# Research: sources/perfetto/src/trace_processor/perfetto_sql/engine/runtime_table_function.h

Source group: `group-007521-a0bbd1a3b053`
Grouped report: `Docs/researches/groups/group-007521-a0bbd1a3b053_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/runtime_table_function.h`
Purpose: declares the runtime table-function virtual table module and its state layout.

- Important symbols:
  - `State`: stores owning connection pointer, SQL definition, parsed prototype, return schema, and optional `temporary_create_stmt`.
  - Column helpers: `IsReturnValueColumn`, `IsArgumentColumn`, `IsPrimaryKeyColumn`, `TotalColumnCount`.
  - `Context`: `ModuleStateManager` plus `temporary_create_state`.
  - `Vtab`: persistent state plus optional reusable prepared statement.
  - `Cursor`: active prepared statement, EOF bit, and synthetic row counter.
- Dependencies: parser `FunctionPrototype`, SQLite module abstractions, `SqlSource`, `SqliteConnection`, SQL argument utilities.
- Integration role: schema contract shared by `PerfettoSqlConnection` and the runtime table-function implementation.
- Risks:
  - `connection` is non-owning.
  - Table schema layout is partly implicit: return columns, hidden args, then hidden PK.
- Study notes: savepoint/release/rollback methods forward directly into `ModuleStateManager`, so transactional visibility is important.
