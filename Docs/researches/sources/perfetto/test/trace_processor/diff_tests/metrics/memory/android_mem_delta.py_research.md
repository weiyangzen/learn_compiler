# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/memory/android_mem_delta.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/memory/android_mem_delta.py`
Purpose: synthetic monotonically changing RSS samples for delta/min/max/avg computation. Important symbols: one process `com.my.pkg`, repeated `file_member` rss samples from 10000 down to 6000. Dependencies/integration: consumed by `android_mem`. Risks/study notes: verifies counter-like interpretation of RSS values, not allocation events.
