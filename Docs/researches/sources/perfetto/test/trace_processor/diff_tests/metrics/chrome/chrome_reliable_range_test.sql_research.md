# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/chrome_reliable_range_test.sql

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/chrome/chrome_reliable_range_test.sql`
- Purpose: thin wrapper test for the `chrome_reliable_range.sql` metric.
- Important configuration: runs the metric and selects `start`, `reason`, `debug_limiting_upid`, `debug_limiting_utid`.
- Dependencies/integration: reused by multiple blueprint methods in `metrics/chrome/tests.py` with different input traces.
- Risks/study notes: output schema itself documents what the metric is expected to explain when the reliable range is limited.
