# Research: sources/perfetto/src/traced/probes/statsd_client/common.h

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/statsd_client/common.h`
Small header exposing `CreateStatsdShellConfig(const DataSourceConfig&)`. Its integration role is to keep config translation reusable between probe setup and tests. Study note: it includes `probes_data_source.h` only to pick up `DataSourceConfig` transitively, so dependency footprint is broader than the function body suggests.
