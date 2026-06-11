# Research: sources/perfetto/src/trace_processor/importers/archive/gzip_trace_parser.cc

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/archive/gzip_trace_parser.cc`
- Purpose: streaming gzip decompressor that forwards decompressed chunks to an inner `ChunkedTraceReader`.
- Important symbols/config: strips optional systrace headers (`TRACE:\n` / `done. TRACE:\n`) on first chunk; uses a 32 MiB output buffer; supports concatenated gzip streams by resetting the decompressor at EOF.
- Dependencies/integration: either wraps an explicit inner reader or lazily creates a `ForwardingTraceParser` via `TraceProcessorContext` and `trace_file_tracker`.
- Risks/study notes: `OnPushDataToSorter` hard-fails on incomplete gzip state; decompressed output is only forwarded when the buffer fills or a gzip stream ends, so latency can be chunk-size dependent.
