# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/config/trace_config_builder.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/config/trace_config_builder.ts`
- Purpose: mutable builder for protobuf `TraceConfig` assembled from higher-level probes.
- Important symbols/config: `FTRACE_DS`, `DEFAULT_BUFFER_ID`, record/buffer mode types, `addDataSource()/addBuffer()`, helper mutators for ftrace/atrace/track_event, `toTraceConfig()`.
- Dependencies/integration: used by every probe and by buffer config/session pages.
- Risks/study notes: data sources are keyed by `name + targetBufId`, so the same DS name can exist once per buffer target; buffer ordering matters because `targetBuffer` is positional at serialization time.
