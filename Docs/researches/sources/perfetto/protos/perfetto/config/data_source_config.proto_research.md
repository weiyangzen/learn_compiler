# Research: sources/perfetto/protos/perfetto/config/data_source_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/data_source_config.proto`
Central aggregation schema `DataSourceConfig` that binds generic session/runtime fields to many source-specific config protos. Important generic symbols include `name`, `target_buffer`/`target_buffer_name`, service-overwritten fields like `trace_duration_ms`, `stop_timeout_ms`, `session_initiator`, `tracing_session_id`, `buffer_exhausted_policy`, `priority_boost`, `protovm_config`, and fallback `legacy_config`; almost all source-specific fields are marked `[lazy = true]` to avoid pulling those types into tracing core. Integration role is the ABI/config junction between trace consumer, service, and producers, with explicit comments on field semantics, compatibility, and special cases like `chrome_config` and interceptor rerouting. Risks are high because this is protocol surface area: field IDs matter, some fields are consumer-write-forbidden, `target_buffer` has overloaded semantics, and new data sources must preserve lazy/non-lazy conventions.
