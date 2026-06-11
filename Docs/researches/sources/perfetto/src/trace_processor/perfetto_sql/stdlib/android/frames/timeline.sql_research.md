# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/frames/timeline.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/frames/timeline.sql`
Purpose: reconstructs frame timelines across modern and legacy SDKs by linking `Choreographer#doFrame`, `DrawFrame`, and frame-timeline slices. Important symbols: `_get_frame_table_with_id`, `android_frames_choreographer_do_frame`, `android_frames_draw_frame`, `_distinct_*timeline*` staging tables, `android_frames_layers`, `android_frames`, `android_first_frame_after`. Deps: `slices.with_context`, `android.frames.timeline_maxsdk28`, actual/expected timeline slice tables. Integration role: foundational frame model used by CUJ and per-frame metrics modules. Risks/study notes: slice-name parsing is intentionally “use with caution”, multi-layer handling is incomplete (`TODO` around correct DrawFrame matching), and selection between SDK paths depends on presence of `actual_frame_timeline_slice`.
