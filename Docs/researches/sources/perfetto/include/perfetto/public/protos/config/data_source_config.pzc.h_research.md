# Research: sources/perfetto/include/perfetto/public/protos/config/data_source_config.pzc.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/protos/config/data_source_config.pzc.h`
- Purpose: generated `DataSourceConfig` schema surface with a very wide field set for service-to-producer configuration.
- Key symbols: nested enums `SessionInitiator`, `BufferExhaustedPolicy`; top-level fields for generic config (`name`, buffers, durations, policies, IDs) plus many source-specific submessages (`ftrace_config`, `track_event_config`, `protovm_config`, etc.).
- Dependencies/integration: this is the likely payload seen by `PerfettoDsOnSetupCb` as serialized bytes; ties public data-source ABI to service config schema.
- Risks/study notes: massive sparse field numbering with many forward declarations; only declarations are present here, so consumers need matching generated headers for nested configs they actually inspect.
