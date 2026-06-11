# Research: sources/perfetto/src/trace_processor/read_trace_internal.cc

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/read_trace_internal.cc`
Purpose: implements file-backed trace ingestion using either mmap or chunked `read()`. Important symbols are `kChunkSize`, `ReadTraceUsingRead`, and `ReadTraceUnfinalized`; the mmap path slices the whole mapped file into 128 MiB chunks to preserve progress updates before calling `tp->Parse`. Dependencies include file utilities, mmap wrappers, `TraceBlob`/`TraceBlobView`, and `TraceProcessor`. Risks/study: in the mmap path `progress_callback(bytes_read)` is invoked unconditionally even though the API default is an empty `std::function`, which is a visible bad-function-call hazard if callers omit the callback.
