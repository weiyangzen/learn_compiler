# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/common/tests.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/common/tests.py`
Purpose: tests the `clone_duration` metric for service clone timing per buffer. Important symbols: `CloneDurationMetrics`, `Metric('clone_duration')`, proto fields `clone_started`, `buffer_cloned`, and expected output `clone_duration.by_buffer { buffer, duration_ns }`. Dependencies/integration: synthetic `TextProto` traces emulate service events; metric is expected to emit nothing when start or clone events are missing. Risks/study notes: semantics hinge on timestamp deltas and presence/absence rules; good reference for “empty metric instead of partial result” behavior.
