# Research: sources/perfetto/protos/perfetto/config/android/kernel_wakelocks_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/android/kernel_wakelocks_config.proto`
Defines `KernelWakelocksConfig` for `android.kernel_wakelocks`. Single `poll_ms` field controls sampling frequency of kernel/native wakelock state. Integration is direct via `DataSourceConfig.kernel_wakelocks_config`. Study note: unlike `AppWakelocksConfig`, this schema exposes no filtering/compression knobs.
