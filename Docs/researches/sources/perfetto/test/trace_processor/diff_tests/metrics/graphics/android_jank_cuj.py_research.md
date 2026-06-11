# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/android_jank_cuj.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/android_jank_cuj.py`
Purpose: large synthetic trace for `android_jank_cuj` covering CUJ lifecycle, app/SF frames, sched, JIT, binder, GPU, and RenderEngine causes. Important symbols: many helpers (`add_frame`, `add_sf_frame`, `add_actual_surface_frame_events`, etc.), CUJ track ids/constants, and emitted counters such as `#totalFrames`, `#missedFrames`, `#weightedJank`, `#maxFrameTimeMillis`. Dependencies/integration: relies on `synth_common` to emit process/thread descriptors, track slices, frame-timeline events, sched slices, binder transactions, and SurfaceFlinger activity. Risks/study notes: this is the core fixture for several downstream tests; important edge cases include canceled CUJs, unmatched actual timeline slices, multi-layer frames, delayed starts, stuffing vs missed classification, and second-layer association with a later SF frame.
