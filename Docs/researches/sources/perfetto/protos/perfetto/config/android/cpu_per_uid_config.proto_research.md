# Research: sources/perfetto/protos/perfetto/config/android/cpu_per_uid_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/android/cpu_per_uid_config.proto`
Very small config message `CpuPerUidConfig` for `android.cpu_per_uid`. Only field is `poll_ms`, so behavior is entirely controlled by sampling frequency. Integration is minimal through `DataSourceConfig.cpu_per_uid_config`. Study note: schema surface is intentionally narrow, implying most behavior lives in producer defaults.
