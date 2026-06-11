# Research: sources/perfetto/protos/perfetto/trace_processor/serialization.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace_processor/serialization.proto`
Purpose: schema for serializing trace-processor storage internals. Important symbols: `SerializedTraceProcessor`, `SerializedTraceProcessorPacket`, `SerializedColumn`, nested `BitVector`, and `Storage` oneof covering dummy, numeric, string, ID, set-ID, and overlay storage types. Integration role: internal persistence/marshalling of TP table storage. Risks/study: comments explicitly mark it non-API; overlay nesting means recursive decoding is required.
