# Research: sources/perfetto/protos/perfetto/config/chrome/system_metrics.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/chrome/system_metrics.proto`
Defines `ChromiumSystemMetricsConfig` with a single `sampling_interval_ms`. Purpose is sampling counters for `org.chromium.system_metrics`. Integration is simple through `DataSourceConfig.chromium_system_metrics`. Study note: minimal schema suggests metric selection is fixed or descriptor-driven elsewhere.
