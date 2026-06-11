# Research: sources/perfetto/protos/perfetto/metrics/android/cpu_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/cpu_metric.proto`
Core Android CPU usage output schema importing `process_metadata.proto`, with reusable `Metrics` and hierarchical `CoreData`, `CoreTypeData`, `Thread`, and `Process` breakdowns. It models runtime, cycles, and frequency summaries at process/thread/core/core-type granularity. Integration role is foundational: many higher-level metrics can reuse or align with these breakdowns, so field-number stability and unit clarity matter.
