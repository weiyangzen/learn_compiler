# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/events.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/events.sql`
- Purpose: expose ftrace, graphics frame, GPU, and frame-timeline events. Key views/tables: `ftrace_event`, deprecated alias `raw`, `frame_slice`, `gpu_slice`, `expected_frame_timeline_slice`, `actual_frame_timeline_slice`; heavy use of `extract_arg` and `process_track`. Integration: typed event projections for Android graphics/UI analysis. Risks: many columns are arg-derived and nullable; this file encodes track-type strings like `graphics_frame_event` and `android_actual_frame_timeline`, so upstream naming changes break coverage.
