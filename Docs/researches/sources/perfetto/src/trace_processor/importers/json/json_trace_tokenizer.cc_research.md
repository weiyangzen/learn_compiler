# Research: sources/perfetto/src/trace_processor/importers/json/json_trace_tokenizer.cc

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/json/json_trace_tokenizer.cc`
- Purpose: incremental tokenizer for Chrome-style JSON traces, top-level trace-event arrays, embedded `systemTraceEvents` strings, and legacy V8 CPU profile packets.
- Important symbols: low-level readers (`ReadOneJsonString`, `SkipOneJsonValue`, `ReadOneJsonKey`, `ReadOneSystemTraceLine`), `JsonSink`/`SystraceSink`/`V8Sink`, parse state machine (`TraceFormat`, `TracePosition`), `ParseTraceEventContents`, `ParseV8SampleEvent`.
- Dependencies: JSON parser, stats tracker, clock tracker, sorter streams, `JsonTraceParser`, `LegacyV8CpuProfileTracker`, systrace tokenizer, Murmur hash helpers.
- Integration role: importer front-end that buffers partial chunks, tokenizes without materializing the full JSON AST, and routes normalized events to parser streams.
- Risks: custom top-level parser is intentionally permissive but complex; partial-buffer correctness depends on `position_`/`offset_` invariants. Some invalid input is treated as recoverable stats increments; others are fatal. `buffer_` can grow until enough data arrives to finish a token/value.
- Study notes: timestamps are coerced from ints, doubles, or numeric strings into nanoseconds-by-1000 scaling; `id2` local/global async cookies are hashed with category to derive legacy async track ids.
