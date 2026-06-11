# Research: sources/perfetto/protos/perfetto/metrics/android/io_unagg_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/io_unagg_metric.proto`
Unaggregated F2FS write attribution by thread/process/inode/device. Standalone schema and explicitly documented as potentially large output. Main risk is output explosion; the narrow field set shows this is for drill-down attribution rather than general dashboards.
