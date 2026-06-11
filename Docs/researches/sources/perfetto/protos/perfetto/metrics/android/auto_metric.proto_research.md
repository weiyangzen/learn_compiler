# Research: sources/perfetto/protos/perfetto/metrics/android/auto_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/auto_metric.proto`
Android Auto multiuser metric with repeated `EventData` for user switches and nested `UserData` capturing prior-user resource usage. Standalone schema. Integration role is specialized automotive UX/perf analysis; main study note is that event boundaries are represented by string labels (`start_event`, `end_event`) rather than enums.
