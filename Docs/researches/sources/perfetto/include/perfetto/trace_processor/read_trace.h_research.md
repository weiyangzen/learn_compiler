# Research: sources/perfetto/include/perfetto/trace_processor/read_trace.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/trace_processor/read_trace.h`
Declares convenience helpers for reading a trace file into a `TraceProcessor` and for standalone decompression. Important APIs are `ReadTrace(...)`, with progress callback and optional `NotifyEndOfFile`, and `DecompressTrace(...)`. Dependencies are `status.h` and standard callback/container headers; integration role is embedder convenience above the lower-level `Parse` API. Risk/study note: `call_notify_end_of_file` changes parser finalization semantics, so repeated/streaming uses need care.
