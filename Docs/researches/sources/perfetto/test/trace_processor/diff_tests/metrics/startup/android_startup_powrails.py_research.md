# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_powrails.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_powrails.py`
Purpose: synthetic power-rail samples for `android_powrails`. Important symbols: `add_power_rails_desc` for three rails and `add_power_rails_data` at 5 ms and 7 ms. Dependencies/integration: consumed by power-rail metric logic. Risks/study notes: tiny fixture isolates rail-description lookup and delta/aggregation behavior.
