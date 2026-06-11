# Research: sources/perfetto/protos/perfetto/metrics/android/io_metric.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/io_metric.proto`
Aggregated Android I/O metric focused on F2FS counters and write statistics. No imports, with nested `F2fsCounterStats` and `F2fsWriteStats`. Study note: field names imply aggregation dimensions but do not encode filesystem/device identifiers, so scope is global over the analyzed trace selection.
