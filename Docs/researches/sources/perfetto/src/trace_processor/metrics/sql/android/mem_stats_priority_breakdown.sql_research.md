# Research: sources/perfetto/src/trace_processor/metrics/sql/android/mem_stats_priority_breakdown.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/mem_stats_priority_breakdown.sql`
Templated helper that groups an existing `{{table_name}}_by_oom_span` dataset by process and coarse OOM-priority bucket. It emits `{{table_name}}_by_priority_stats` and `{{table_name}}_by_priority_stats_proto` using a fixed threshold ladder from `native` through `cached` and `AndroidMemoryMetric_Counter(min,max,avg)`. Integration role is reusable memory-summary bucketing; study note: priority buckets are hard-coded to Android `oom_score_adj` ranges.
