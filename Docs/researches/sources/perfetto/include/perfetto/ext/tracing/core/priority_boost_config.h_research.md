# Research: sources/perfetto/include/perfetto/ext/tracing/core/priority_boost_config.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/tracing/core/priority_boost_config.h`
Inline translator from generated `PriorityBoostConfig` proto to `base::SchedPolicyAndPrio`. It validates legal priority ranges for `SCHED_OTHER` and `SCHED_FIFO`, returns `StatusOr`, and hard-fails unreachable enum cases with `PERFETTO_CHECK(false)`. Risk is config/schema expansion: any new proto enum requires updating this switch or callers hit the check.
