# Research: sources/perfetto/src/trace_processor/rpc/query_result_serializer.cc

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/rpc/query_result_serializer.cc`
Purpose: serializes SQL iterator results into batched `QueryResult` protos optimized for transport to JS/native clients. Important symbols are `QueryResultSerializer`, `SerializeMetadata`, `SerializeBatch`, `MaybeSerializeError`, the packed varint/double buffers, merged NUL-separated `string_cells`, separate `blob_cells`, and reserved padding field `kPaddingFieldId = 7` used to align doubles to 64-bit offsets. Dependencies are `Iterator`, protozero packed-field writers, and trace-processor query-result protos. Integration role is foundational for RPC query streaming and HTTP chunked query responses. Risks/study: batch sizing is approximate, rows are never split across batches, very large single rows can still overflow max message size upstream, and the encoding strategy is intentionally custom rather than one repeated proto field per cell.
