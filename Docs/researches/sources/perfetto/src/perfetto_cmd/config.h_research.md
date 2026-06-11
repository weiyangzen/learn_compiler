# Research: sources/perfetto/src/perfetto_cmd/config.h

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/perfetto_cmd/config.h`
- Purpose: declares the lightweight config input struct and conversion API.
- Important symbols: `ConfigOptions` defaults (`time = "10s"`, `buffer_size = "32mb"`) and `CreateConfigFromOptions`.
- Dependencies/integration: only forward-declares `TraceConfig`; keeps CLI option parsing decoupled from full protobuf includes.
- Risks/study notes: structure intentionally models only a small subset of trace configuration, so callers needing advanced features must use full proto/pbtxt config paths.
