# Research: sources/perfetto/test/trace_processor/diff_tests/parser/smoke/tests_compute_metrics.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/smoke/tests_compute_metrics.py`
- Purpose: smoke tests that compute derived metrics over parsed traces.
- Important symbols: thread CPU time aggregation query and `RUN_METRIC('android/android_proxy_power.sql')` followed by manual querying of `power_per_thread`.
- Dependencies/integration: bridges parser correctness with metric execution correctness.
- Risks/study notes: the proxy-power test mutates schema (`DROP VIEW device`, `CREATE TABLE device`), so it is also exercising metric configurability assumptions.
