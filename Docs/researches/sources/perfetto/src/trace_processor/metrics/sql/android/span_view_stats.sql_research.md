# Research: sources/perfetto/src/trace_processor/metrics/sql/android/span_view_stats.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/span_view_stats.sql`
Templated helper for aggregated span statistics. It computes `{{table_name}}_delta` as the maximum rise above the historical minimum per process, then `{{table_name}}_stats` with min/max/time-weighted avg/max-delta, and finally `{{table_name}}_stats_proto` as `AndroidMemoryMetric_Counter`. Integration role is reusable memory-counter summarization; study note: `delta` is not end-minus-start but max excursion from the running minimum.
