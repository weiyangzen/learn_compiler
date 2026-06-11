# Research: sources/perfetto/protos/perfetto/metrics/android/app_process_starts_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/app_process_starts_metric.proto`
Process-start summary for apps started after boot-complete, with repeated `ProcessStart` lists for all apps, broadcast-started apps, and service-started apps. No imports. It is an output-only boot-analysis helper; main risk is interpreting `proc_start_dur`, `bind_app_dur`, `intent_dur`, and `total_dur` as overlapping rather than strictly additive unless query logic guarantees that relationship.
