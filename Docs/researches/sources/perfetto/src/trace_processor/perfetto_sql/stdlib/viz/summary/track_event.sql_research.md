# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/summary/track_event.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/summary/track_event.sql`
- Purpose: summarize track-event UI tracks and ordering. Important symbols: `_track_event_tracks_unordered`, `_min_ts_per_track`, `_track_event_has_children`, `_track_event_tracks_ordered_groups`; uses `track`, `counter_track`, `_track_event_tracks_with_callstacks`, arg-derived ordering metadata. Integration: drives track grouping/order/metadata for track-event visualization. Risks/study notes: ordering policy depends on source args (`child_ordering`, `sibling_order_rank`) and mixed counter/slice data; chronological order relies on minimum timestamp presence.
