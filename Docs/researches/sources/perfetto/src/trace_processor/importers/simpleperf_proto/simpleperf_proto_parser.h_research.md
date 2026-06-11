# Research: sources/perfetto/src/trace_processor/importers/simpleperf_proto/simpleperf_proto_parser.h

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/simpleperf_proto/simpleperf_proto_parser.h`
Purpose: declares the sorter sink and event payload for simpleperf import. `SimpleperfProtoEvent` carries a normalized timestamp and raw record blob.

Dependencies: `TraceBlobView`, `SimpleperfProtoTracker`, `TraceSorter`, and `TraceProcessorContext`. Study note: the parser consumes raw record bytes directly, so the tokenizer is intentionally lightweight beyond framing and metadata extraction.
