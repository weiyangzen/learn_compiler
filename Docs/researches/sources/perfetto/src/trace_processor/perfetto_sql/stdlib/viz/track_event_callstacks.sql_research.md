# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/track_event_callstacks.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/track_event_callstacks.sql`
- Purpose: private `_track_event_tracks_with_callstacks` table listing track IDs backed by `__intrinsic_track_event_callstacks`. Integration: UI feature flagging for callstack tabs on track-event tracks. Risk: narrow/private surface; consumers should not assume broader semantics than “track has callstacks”.
