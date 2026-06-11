# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/frames/timeline_maxsdk28.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/frames/timeline_maxsdk28.sql`
Purpose: best-effort frame reconstruction for pre-frame-timeline Android releases. Important symbols: `_frames_maxsdk_28` built from main-thread `Choreographer#doFrame` and subsequent `DrawFrame` slices. Deps: `slices.with_context`, `thread_slice`, `process`. Integration role: fallback source consumed by `timeline.sql` when modern frame timelines are absent. Risks/study notes: frame IDs are synthetic row numbers, not real vsync IDs, and matching DrawFrame by process/time window is heuristic.
