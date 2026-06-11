# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/tabs/config.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/tabs/config.ts`
- Purpose: surfaces trace configuration protobuf text extracted from metadata, including multi-trace labeling.
- Important symbols: `loadConfigData`, `ConfigEntry`, `ConfigTab`; query uses `std.traceinfo.trace` and `extract_metadata_for_trace(..., 'trace_config_pbtxt')`.
- Dependencies: `getTraceInfos`, `CodeSnippet`, `EmptyState`, `Section`, query decoders `NUM_NULL/STR_NULL/UNKNOWN`.
- Integration role: optional tab shown when configs exist; supports multi-trace sessions and downloadable text files.
- Risks: `configText` is coerced with `String(it.configText)`, so non-string payloads are accepted but may lose type fidelity.
