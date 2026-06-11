# Research: sources/perfetto/src/trace_processor/metrics/sql/android/jank/cujs_boundaries.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/jank/cujs_boundaries.sql`
Computes CUJ boundaries and per-frame boundaries across app main/render threads and SurfaceFlinger threads, using CUJ markers, frame timelines, `doFrame`/`DrawFrame` slices, and several fallback heuristics. Important tables are `android_jank_cuj_vsync_boundary`, `android_jank_cuj_main_thread_frame_boundary`, `android_jank_cuj_boundary`, `android_jank_cuj_sf_main_thread_frame_boundary`, and the related `*_cuj_boundary` tables; dependencies include `_android_jank_cuj_do_frames`, `expected_frame_timeline_slice`, `actual_frame_timeline_slice`, and slices extracted earlier. Risks/study notes: this file contains clock-drift guards and missing-timeline fallbacks, so it is heuristic by design; the frame-boundary logic deliberately shifts starts using previous-frame end to avoid overlaps.
