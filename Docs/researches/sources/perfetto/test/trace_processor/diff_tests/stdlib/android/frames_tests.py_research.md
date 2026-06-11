# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/android/frames_tests.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/frames_tests.py`
- Purpose: extensive stdlib tests for Android frame timeline and per-frame metrics.
- Important symbols: modules `android.frames.timeline` and `android.frames.per_frame_metrics`; tables/functions such as `android_frames`, `android_frames_layers`, `android_frames_choreographer_do_frame`, `android_first_frame_after`, `android_frames_overrun`, `android_cpu_time_per_frame`, `android_frame_stats`.
- Dependencies/integration: built atop graphics metric fixture traces, joining frame timeline slices with render/UI thread metadata and frame timeline IDs.
- Risks/study notes: one of the richer semantic specs in the subset; validates duplicate draw frames, missing actual-frame timeline IDs, per-layer expansion, and jank classification thresholds.
