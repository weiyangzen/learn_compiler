# Research: sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_value.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_value.h`
Purpose: wrappers for extracting values from `sqlite3_value*`.

Important symbols/configuration: accessors for numeric type, raw type, null test, int64, double, text, blob, byte count, and typed pointer lookup.

Dependencies/integration: shared by SQL function/module implementations.

Risks/study notes: returned text/blob pointers obey SQLite lifetimes; wrapper does not enforce copying.
