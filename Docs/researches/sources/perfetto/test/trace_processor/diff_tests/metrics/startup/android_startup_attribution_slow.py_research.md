# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_attribution_slow.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_attribution_slow.py`
Purpose: slow-timescale variant of startup attribution with dense repeated JIT slices. Important symbols: `to_s(ts)` scaling helper, loops generating many `JIT compiling` slices, otherwise similar event taxonomy to the fast version. Dependencies/integration: same metric path as the fast fixture, but exercises longer-duration and larger-volume behavior. Risks/study notes: useful for performance/regression testing in attribution SQL because it increases slice count substantially while preserving semantics.
