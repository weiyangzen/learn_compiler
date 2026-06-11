# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/memory/general.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/memory/general.sql`
Purpose: shared process-counter normalization.

Important symbols/configuration: `_all_counters_per_process` converts process counter samples into `(ts, dur)` spans using `lead(ts, ..., end_ts/trace_end()+1) - ts`, keeping `upid/value/track_id/name`.

Dependencies: `counter`, `process_counter_track`, `process`.

Integration role: base view for RSS/swap composition.

Risks/study notes: duration default uses process `end_ts` or `trace_end()` plus one, which is a slightly unusual closed/open interval choice; only counters with non-null `upid` are retained.
