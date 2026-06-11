# Research: sources/perfetto/src/trace_processor/importers/simpleperf_proto/simpleperf_proto_tokenizer.h

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/simpleperf_proto/simpleperf_proto_tokenizer.h`
Purpose: declares the simpleperf chunked tokenizer. It owns the byte reader, parser stream, parse state, last seen timestamp, and shared metadata tracker.

Important symbols: `Parse`, `OnPushDataToSorter`, no-op `OnEventsFullyExtracted`, and the four private parse-phase helpers. Study note: the header makes clear the tokenizer and parser share metadata through an in-memory `SimpleperfProtoTracker` instead of sequence state.
