# Research: sources/perfetto/protos/perfetto/config/android/android_system_property_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/android/android_system_property_config.proto`
Defines `AndroidSystemPropertyConfig` for a polling data source over Android system properties. Important fields are `poll_ms` and repeated `property_name`, with an inline contract that names must start with `debug.tracing.` and polling should stay above 100 ms. Integration is straightforward: a lightweight config message consumed by `DataSourceConfig.android_system_property_config`. Risk is mostly misconfiguration: unsupported property namespaces or overly aggressive polling.
