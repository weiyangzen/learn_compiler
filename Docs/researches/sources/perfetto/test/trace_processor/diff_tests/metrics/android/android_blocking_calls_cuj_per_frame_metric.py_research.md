# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/android/android_blocking_calls_cuj_per_frame_metric.py

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/android/android_blocking_calls_cuj_per_frame_metric.py`
- Purpose: synthetic trace for per-frame CUJ blocking-call attribution across multiple CUJ instances and frame-boundary-crossing slices.
- Important symbols: helpers `add_blocking_calls_per_frame_multiple_cuj_instance`, `add_blocking_call_crossing_frame_boundary`, `add_ignored_latency_cujs`; defines expected/actual frame events, Choreographer slices, render-thread `DrawFrames`, and blocking slices.
- Dependencies/integration: consumed by `test_android_blocking_calls_cuj_per_frame`; uses frame timeline plus atrace conventions from `synth_common`.
- Risks/study notes: built to test slicing/clipping against frame intervals, not just CUJ lifetime. Marker timestamps are precise and should be treated as intentional edge cases.
