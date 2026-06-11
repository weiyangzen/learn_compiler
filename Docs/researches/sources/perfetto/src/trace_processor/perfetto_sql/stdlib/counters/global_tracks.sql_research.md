# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/counters/global_tracks.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/counters/global_tracks.sql`
Purpose: helper to test whether a counter track’s dimension args contain only `name`.

Important symbols/configuration: `_counter_track_is_only_name_dimension(track_id)` checks `counter_track.dimension_arg_set_id` joined to `args` and rejects any key other than `name`.

Dependencies: `counter_track`, `args`.

Integration role: likely used by higher-level counter utilities to distinguish globally keyed tracks from richly dimensioned ones.

Risks/study notes: empty dimension arg sets return true; semantics depend on `dimension_arg_set_id` encoding all dimensions through `args`.
