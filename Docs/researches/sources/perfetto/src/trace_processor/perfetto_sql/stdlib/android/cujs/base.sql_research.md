# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/cujs/base.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/cujs/base.sql`
Purpose: foundational CUJ extraction from jank slices, frame tracker markers, frame timelines, and doFrame slices. Important symbols: macro `_is_jank_slice`, tables `_jank_cujs_slices`, `_cuj_state_markers`, `_cuj_instant_events`, `_android_jank_cuj_do_frames`, public `android_jank_cuj`, helper `_extract_cuj_name_from_slice`, plus frame-overlap views. Deps: `android.frames.timeline` and many base slice/process/thread tables. Integration role: core model underpinning later CUJ counters, per-thread views, and SysUI-specific variants. Risks/study notes: marker/slice-name parsing is highly convention-based, cancellation fallback uses a `<4ms` heuristic, and frame overlap logic may duplicate/aggregate across layers.
