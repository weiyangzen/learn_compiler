# Research: sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_trace_tokenizer.cc

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_trace_tokenizer.cc`
- Purpose: chunked FXT tokenizer that reassembles variable-length records, resolves provider-local string/thread tables, and routes data either directly into trace state or through a `TraceSorter::Stream<FuchsiaRecord>` for timestamp ordering.
- Important symbols: record/metadata type constants, `Parse` state machine around `leftover_bytes_`, `ParseRecord`, `RegisterProvider`, `proto_trace_data_` accumulation for embedded Perfetto blobs, and `process_id_` lookup used to extract process koids from thread kernel-object args.
- Dependencies: `FuchsiaTraceParser`, `fuchsia_trace_utils::RecordCursor`/`TicksToNs`, `ProtoTraceReader`, `ClockTracker`, `ProcessTracker`, `StatsTracker`, `TraceStorage`, and `TraceSorter`.
- Integration role: front-end for Fuchsia traces inside trace processor; emits sorted `FuchsiaRecord`s to the parser and hands concatenated embedded Perfetto proto blobs to `ProtoTraceReader` after each parse pass.
- Risks: frequent raw `reinterpret_cast<const uint64_t*>` header reads assume safe alignment; invalid string/thread refs mostly degrade via stats increments and silent drops; kernel thread handling includes a documented “gross hack” mutating parser thread state directly and truncates 64-bit koids to 32-bit Perfetto ids.
- Study notes: event and scheduler records are timestamp-normalized via boottime clock snapshots before entering the sorter; blob type `3` is special-cased as embedded Perfetto data; provider switching depends on metadata records, so malformed metadata can invalidate all following non-metadata records.
