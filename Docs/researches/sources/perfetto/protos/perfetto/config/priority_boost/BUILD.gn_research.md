# Research: sources/perfetto/protos/perfetto/config/priority_boost/BUILD.gn

Source group: `group-007472-7df230659b7c`
Grouped report: `Docs/researches/groups/group-007472-7df230659b7c_research.md`

## `sources/perfetto/protos/perfetto/config/priority_boost/BUILD.gn`
Purpose: GN target registering the scheduler-priority boost config proto for code generation.

Important symbols/configuration:
- Uses `perfetto_proto_library("@TYPE@")`.
- Single source: `priority_boost_config.proto`.

Dependencies/integration role:
- Feeds generated bindings for `PriorityBoostConfig`, which is embedded in both `DataSourceConfig` and `TraceConfig` in the merged schema.
- Like the other GN files, delegates actual generation behavior to `proto_library.gni`.

Risks:
- Build-only glue; correctness hinges on the proto file staying in sync with references from merged config generation.
- The 2025 copyright suggests this target is relatively new, so downstream consumers may lag.

Study notes:
- This file matters mostly because `PriorityBoostConfig` is shared across multiple config layers rather than tied to one data source.
