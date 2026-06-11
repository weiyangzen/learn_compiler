# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/frame_blocking_calls/blocking_calls_aggregation.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/frame_blocking_calls/blocking_calls_aggregation.sql`
Purpose: intersects critical blocking calls with extended CUJ frame boundaries to attribute blocking time per frame. Important symbols: `_extended_frame_boundary`, `_blocking_calls_frame_cuj`. Deps: `android.critical_blocking_calls`, `android.cujs.base`, frame overlap tables, window `lead`. Integration role: bridge between low-level blocking calls and user-visible jank/CUJ frames. Risks/study notes: frame extension is heuristic and may still miss long calls or create overlap ambiguity; join matches UI or RenderThread only.
