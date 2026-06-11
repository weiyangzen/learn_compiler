# Research: sources/perfetto/ui/src/core/trace_stream.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/trace_stream.ts`
- Purpose: chunked streaming abstractions for files, array buffers, HTTP fetches, and multi-file TAR-on-the-fly packaging.
- Important symbols/config: `TRACE_SLICE_SIZE = 32 MiB`; `TraceFileStream`, `TraceBufferStream`, `TraceHttpStream`, `TraceMultipleFilesStream`; TAR state machine types.
- Dependencies/integration: `load_trace.ts` reads these streams and feeds chunks to the engine parser. Multi-file streaming relies on TraceProcessor TAR import support.
- Risks/study notes: `TraceBufferStream` explicitly requires a real `ArrayBuffer`, not a `Uint8Array`, to avoid subtle slice semantics. In `TraceMultipleFilesStream`, the `CONTENT` state adds `bytesRead` using the inner stream’s cumulative byte count, which is worth auditing for double-counting across multiple chunks of one file.
