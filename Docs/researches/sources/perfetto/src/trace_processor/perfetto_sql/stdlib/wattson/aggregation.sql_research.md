# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/aggregation.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/aggregation.sql`
Purpose: top-level Wattson aggregation layer for windowed reporting, exposing thread/process attribution, subsystem rail breakdowns, and shared metric metadata. Important symbols: `_wattson_threads_aggregation` does the low-level rollup of task-attributed active energy plus `_filter_idle_attribution` idle-transition cost; `wattson_threads_aggregation` first intersects `_estimates_w_tasks_attribution` with caller windows; `wattson_rails_aggregation` converts wide base-component averages into flat `CORE`/`POLICY`/`DSU`/`TOTAL` rows; `wattson_metric_metadata` hardcodes metric/power-model versions and flags crude estimation when cpuidle counters are absent. Dependencies/integration: relies on `intervals.intersect`, CPU idle attribution, base estimates, task attribution, `_wattson_cpus`, and `_wattson_base_components_avg_mw`. Risks/study notes: rail unpivoting is hardcoded to CPUs 0..7; CPU total intentionally sums only `POLICY` and `DSU` to avoid core double counting; thread power is averaged as `total_mw_ns / w.dur`, so zero/invalid window durations would be problematic if passed in.
