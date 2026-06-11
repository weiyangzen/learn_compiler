# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/frames/per_frame_metrics.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/frames/per_frame_metrics.sql`
Purpose: computes per-frame overrun, UI time, app-vsync delay, CPU time, and derived jank flags. Important symbols: `_frame_id_count_in_actual_timeline`, `_frame_id_count_in_expected_timeline`, `android_frames_overrun`, `android_frames_ui_time`, `android_app_vsync_delay_per_frame`, `android_cpu_time_per_frame`, fallback `_estimated_cpu_time_per_frame`, final `android_frame_stats`. Deps: `time.conversion`, `android.frames.timeline`, slice tables. Integration role: main per-frame metrics surface built atop reconstructed frame timelines. Risks/study notes: several “legacy” staging tables and fallback heuristics (`ui_time + 5ms`) indicate approximation when full data is unavailable.
