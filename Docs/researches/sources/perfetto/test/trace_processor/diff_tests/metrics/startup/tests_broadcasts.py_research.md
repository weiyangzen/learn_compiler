# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/startup/tests_broadcasts.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/tests_broadcasts.py`
Purpose: startup sub-suite dedicated to broadcast counting. Important symbols: `StartupBroadcasts` with tests for `android_startup_broadcast.py` and `android_startup_broadcast_multiple.py`. Dependencies/integration: simple harness bindings to `android_startup`. Risks/study notes: separation into its own file suggests broadcast behavior is a distinct regression surface.
