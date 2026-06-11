# Research: sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_column.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_column.h`
Purpose: wrappers around `sqlite3_column_*` APIs.

Important symbols/configuration: accessors for name, count, type, int64, text, double, and `sqlite3_value*`; also includes a `BindPointer` helper that actually forwards to `sqlite3_bind_pointer`.

Dependencies/integration: uses local `sqlite::Type` enum.

Risks/study notes: `BindPointer` is oddly placed in a `column` namespace even though it is a bind operation; consumers need to know the namespace mismatch.
