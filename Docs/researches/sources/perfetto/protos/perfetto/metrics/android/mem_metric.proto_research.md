# Research: sources/perfetto/protos/perfetto/metrics/android/mem_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/mem_metric.proto`
Aggregated Android memory metric with process-name grouping, total counters, and per-priority breakdowns. Important reusable structures are `ProcessMemoryCounters` and scalar `Counter` with min/max/avg/delta, including optional Java heap where ART events exist. Study note: grouping by process name can merge multiple instances, so comments explicitly define tie-breaking behavior for `delta`.
