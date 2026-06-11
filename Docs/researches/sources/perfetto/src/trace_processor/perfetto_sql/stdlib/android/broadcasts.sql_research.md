# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/broadcasts.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/broadcasts.sql`
Purpose: reconstructs system_server broadcast dispatches on Android U+ by pairing queue-running slices with scheduled intent slices. Important symbols: `_extract_broadcast_process_name`, `_android_broadcasts_minsdk_u` table. Deps: `android.freezer` for `_pid_to_upid`, process/process_track/slice tables. Integration role: normalized broadcast-delivery dataset. Risks/study notes: parsing is name-format dependent, “U+” scope is documented rather than programmatically guarded, and joins rely on `parent_id = id` relationships between scheduled and running slices.
