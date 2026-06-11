# Research: sources/perfetto/src/trace_processor/trace_reader_registry.cc

Source group: `group-007538-cc9150536e7f`
Grouped report: `Docs/researches/groups/group-007538-cc9150536e7f_research.md`

## `sources/perfetto/src/trace_processor/trace_reader_registry.cc`
- Purpose: runtime registry mapping `TraceType` to factories for `ChunkedTraceReader` implementations.
- Important symbols: `RegisterPluginTraceReader`, `RegisterFactory`, `CreateTraceReader`, internal `RequiresZlibSupport`.
- Configuration/build behavior: compressed formats are treated specially; if no reader is registered and gzip support is disabled, errors mention missing zlib support rather than generic unsupported type.
- Dependencies: `TraceProcessorContext`, `ChunkedTraceReader`, gzip utility, `TraceTypeToString`.
- Integration role: central factory used by parser startup and plugin importer registration.
- Risks: registry disallows duplicate registration via `PERFETTO_CHECK`. `RequiresZlibSupport` must stay synchronized with `TraceType` enum growth; missing cases fall through to `PERFETTO_FATAL("For GCC")`.
