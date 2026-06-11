# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/frame_timeline/frame_timeline_metric.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/frame_timeline/frame_timeline_metric.py`
Purpose: synthetic trace generator for Android frame timeline metric tests. Important symbols: enum-like classes `JankType`, `PresentType`, `PredictionType`; repeated `trace.add_actual_surface_frame_start_event(...)` / `trace.add_frame_end_event(...)` calls build specific jank combinations and `jank_score` values across several PIDs. Dependencies/integration: depends on `synth_common.create_trace()` and writes serialized proto bytes to `stdout`; consumed later as a trace script by diff tests. Risks/study notes: bitmask combinations such as `JANK_APP_DEADLINE_MISSED | JANK_BUFFER_STUFFING` are the key ABI-like detail; duplicate tokens/display-frame tokens intentionally probe aggregation/dedup behavior.
