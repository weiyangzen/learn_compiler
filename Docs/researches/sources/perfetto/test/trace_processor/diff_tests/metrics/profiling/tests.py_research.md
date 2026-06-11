# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/profiling/tests.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/profiling/tests.py`
Purpose: profiling metric suite for unsymbolized frames, simpleperf, Java heap stats/histograms/class stats. Important symbols: metrics `unsymbolized_frames`, `android_simpleperf`, `java_heap_stats`, `java_heap_histogram`, `java_heap_class_stats`; also a no-heap-graph empty-result case. Dependencies/integration: mixes textproto fixtures, Python-generated trace, and golden files. Risks/study notes: exposes expected proto schemas for heap metrics and the lookup-id normalization used by `unsymbolized_frames`.
