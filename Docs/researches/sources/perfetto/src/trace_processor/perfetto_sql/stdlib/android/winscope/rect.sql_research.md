# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/winscope/rect.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/winscope/rect.sql`
Purpose: publishes Winscope geometric primitives and trace-rect metadata. Important symbols: views `android_winscope_rect`, `android_winscope_transform`, and `android_winscope_trace_rect`; `trace_rect` links rectangles, grouping, depth, visibility, opacity, transform, and border metadata. Dependencies: `__intrinsic_winscope_rect`, `__intrinsic_winscope_transform`, and `__intrinsic_winscope_trace_rect`. Integration role: shared geometry layer reused by other Winscope modules such as SurfaceFlinger or ViewCapture. Risks/study notes: `SELECT *` is used for two views, so intrinsic column ordering/schema changes would propagate directly.
