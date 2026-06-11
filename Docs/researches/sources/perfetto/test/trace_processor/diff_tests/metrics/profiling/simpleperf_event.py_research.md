# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/profiling/simpleperf_event.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/profiling/simpleperf_event.py`
Purpose: synthetic simpleperf counter trace across tids and CPUs. Important symbols: atrace-counter names like `instructions_tid100_cpu0` and `cpu-cycles_tid101_cpu0`, plus process/thread layout for `process_a`, `process_b`, and `simpleperf`. Dependencies/integration: consumed by `android_simpleperf`. Risks/study notes: event names encode metric kind, tid, and cpu in the string, so parser correctness depends on that exact naming convention; timestamps are intentionally out of order.
