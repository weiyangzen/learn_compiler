# Research: sources/perfetto/include/perfetto/public/protos/config/trace_config.pzc.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/protos/config/trace_config.pzc.h`
- Purpose: generated `TraceConfig` schema plus many nested config messages/enums for session setup.
- Key symbols: top-level `TraceConfig` fields for buffers, data sources, duration, flushing, output, triggers, filtering, priority, notes; nested enums such as `LockdownModeOperation`, `CompressionType`, `WriteFlushMode`, `TriggerMode`, `FillPolicy`; nested messages for triggers, filters, buffers, producers, built-in data sources, etc.
- Dependencies/integration: drives tracing-session setup and public producer/service interoperability; reuses `BuiltinClock`, `SemanticType`, and `DataSourceConfig`.
- Risks/study notes: field numbers and enum values are wire-contract critical; string-filter subsystem is modeled directly in config, useful to study if investigating trace redaction or trigger behavior.
