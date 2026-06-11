# Research: sources/perfetto/src/traceconv/utils.cc

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traceconv/utils.cc`
- Purpose: shared I/O and writing helpers for traceconv modes.
- Important symbols: `ReadTraceUnfinalized` chunk-loads traces into `TraceProcessor` with progress output; `IngestTraceOrDie` reparses generated trace proto blobs back into TP; `TraceWriter` and zlib-gated `DeflateTraceWriter` abstract plain vs compressed output.
- Risk/study notes: compression fallback only logs and writes uncompressed when zlib is absent; `ReadTraceUnfinalized` intentionally does not finalize the trace, leaving `NotifyEndOfFile()` to callers.
