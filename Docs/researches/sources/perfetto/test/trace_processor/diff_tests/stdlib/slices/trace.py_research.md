# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/slices/trace.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/slices/trace.py`
Purpose: generates a tiny synthetic trace used by slice stdlib tests. Important symbols are track IDs (`async_track_id`, `process_track`, `thread_track`), process/thread metadata (`pid`, `tid`), and emitted slices `AsyncSlice`, `ProcessSlice`, `ThreadSlice`, and `NestedThreadSlice`. Dependencies are `synth_common.create_trace()`, descriptor helpers, and direct protobuf serialization to `stdout`. Integration role is as a deterministic fixture encoding one process track, one thread track, and a simple nesting pattern for context/hierarchy tests. Risks/study notes: `ms_to_ns` and `seq` are imported/defined but unused in the visible file; the trace is intentionally minimal, so it cannot expose multi-thread or multi-process edge cases.
