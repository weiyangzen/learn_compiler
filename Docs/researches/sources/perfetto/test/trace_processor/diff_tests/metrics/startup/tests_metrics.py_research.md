# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/startup/tests_metrics.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/tests_metrics.py`
Purpose: main startup-related metric suite, spanning startup, attribution, battery, CPU, and powrails. Important symbols: many `Metric('android_startup')` tests plus `android_batt`, `android_cpu`, `android_powrails`; inline expected proto for `android_batt`. Dependencies/integration: aggregates almost all startup synthetic fixtures and several adjacent metrics. Risks/study notes: strong goldens make this a useful map of public startup metric outputs, especially around `ttid`/`ttfd` and attribution variants.
