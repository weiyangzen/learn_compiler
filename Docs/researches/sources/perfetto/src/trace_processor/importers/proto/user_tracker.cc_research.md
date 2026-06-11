# Research: sources/perfetto/src/trace_processor/importers/proto/user_tracker.cc

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/user_tracker.cc`
Purpose: maintains rows in the Android user list table keyed by `android_user_id`. It either updates an existing row’s `type` or inserts a new row and remembers its table ID.

Important symbols: `AddOrUpdateUser` uses `user_rows_` as an in-memory index over `mutable_user_list_table()`. Dependencies are minimal: `TraceStorage`, generated Android table types, and `TraceProcessorContext`. Risk/study note: only `type` is mutable here; any future per-user attributes would need explicit update logic.
