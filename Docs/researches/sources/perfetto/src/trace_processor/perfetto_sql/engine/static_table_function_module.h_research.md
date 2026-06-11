# Research: sources/perfetto/src/trace_processor/perfetto_sql/engine/static_table_function_module.h

Source group: `group-007521-a0bbd1a3b053`
Grouped report: `Docs/researches/groups/group-007521-a0bbd1a3b053_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/engine/static_table_function_module.h`
Purpose: declares the static table-function virtual table adapter.

- Important symbols:
  - `State`: owns a `std::unique_ptr<StaticTableFunction>`.
  - `Context`: `ModuleStateManager` plus create-time state shuttle.
  - `Vtab`: tracks function pointer, transactional state handle, output/arg counts, and `best_idx_num`.
  - `Cursor`: owns plugin cursor, current row index, and argument `SqlValue` buffer.
- Dependencies: `basic_types.h` for `SqlValue`, plugin `registration.h`, `DataframeModule`, SQLite module/binding helpers.
- Integration role: the declaration-side mirror of the `.cc` adapter used by `PerfettoSqlConnection` during initialization of intrinsic/static table functions.
- Risks:
  - Non-owning `function` pointer in `Vtab` depends on state manager lifetime.
  - Transaction support again relies on external state-manager callbacks rather than local logic.
- Study notes: this module is `kCreateOnly`, so instances are created explicitly rather than dynamically overloaded.
