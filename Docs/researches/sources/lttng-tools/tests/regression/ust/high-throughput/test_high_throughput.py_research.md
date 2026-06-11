# Research: sources/lttng-tools/tests/regression/ust/high-throughput/test_high_throughput.py

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/high-throughput/test_high_throughput.py`
- Purpose: checks that under heavy load, `received + discarded == expected` across multiple concurrent traced applications.
- Important symbols: default `app_count` is `2 * online_cpus()`, `events_per_app` is 1,000,000, and `parallel_count_events()` is used for scalable counting.
- Dependencies/integration: requires long-regression mode, `WaitTraceTestApplicationGroup`, and UST event `tp:tptest`.
- Risks/study notes: this is a conservation-of-events test, not a zero-loss test. It is gated out unless long regressions are enabled.
