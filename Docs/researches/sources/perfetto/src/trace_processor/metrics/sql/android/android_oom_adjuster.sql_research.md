# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_oom_adjuster.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_oom_adjuster.sql`
Consumes `android.oom_adjuster`’s `_oom_adjuster_intervals` and enriches each OOM-adjustment interval with `android_oom_adj_score_to_detailed_bucket_name`, then derives transition-count and duration aggregations. Important objects are `android_oom_adj_intervals_with_detailed_bucket_name`, `_oom_adj_events_with_src_bucket`, the three transition-count views, and final `android_oom_adjuster_output` using `AndroidOomAdjusterMetric_*` protos. It integrates as a summarizer of bucket transitions by process, globally, and by reason; risks/study notes: all logic depends on included module output shape, `LAG(bucket)` yields `NULL` for first-seen states, and process-level grouping uses `process_name` so name reuse can merge distinct processes.
