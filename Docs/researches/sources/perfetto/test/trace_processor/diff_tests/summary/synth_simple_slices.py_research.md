# Research: sources/perfetto/test/trace_processor/diff_tests/summary/synth_simple_slices.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/summary/synth_simple_slices.py`
Purpose: tiny synthetic trace used by Metric V2 slice summary tests. Important symbols are one process track, one thread track, and two occurrences each of `ProcessSliceNoThread`, `ThreadSlice1`, and `ThreadSlice2` with distinct durations. Dependencies are `synth_common.create_trace()` and direct serialization to stdout. Integration role is to provide deterministic slice distributions for max, count, sum, and percentile metric tests. Risks/study notes: the trace intentionally mixes process-only and thread-backed slices so metrics can validate dimension ordering and thread-name presence.
