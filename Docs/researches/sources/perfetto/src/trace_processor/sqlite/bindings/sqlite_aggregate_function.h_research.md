# Research: sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_aggregate_function.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_aggregate_function.h`
Purpose: template helpers for implementing SQLite aggregate functions and their per-aggregate contexts.

Important symbols/configuration: `AggregateContext<Impl>` wraps `sqlite3_aggregate_context`, constructing `Impl` on first `Step` and returning a scoped destructor wrapper for `Final`. `AggregateFunction<Impl>` defines the required `Step`/`Final` signatures plus `GetUserData`.

Dependencies/integration: thin abstraction over SQLite C API and `base::ScopedResource`.

Risks/study notes: `GetOrCreateContextForStep` assumes `sqlite3_aggregate_context` allocation succeeds; null handling is only indirect via SQLite behavior.
