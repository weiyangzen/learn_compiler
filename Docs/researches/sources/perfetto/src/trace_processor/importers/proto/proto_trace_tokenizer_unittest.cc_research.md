# Research: sources/perfetto/src/trace_processor/importers/proto/proto_trace_tokenizer_unittest.cc

Source group: `group-007516-078a7a293bcb`
Grouped report: `Docs/researches/groups/group-007516-078a7a293bcb_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/proto_trace_tokenizer_unittest.cc`
Unit tests exercise tokenizer correctness for coalesced and byte-by-byte input, and for skipping unrelated protobuf fields of multiple wire types while still extracting packet payloads in order. The callback-based assertions make the implicit contract explicit: the tokenizer yields raw `TracePacket` payload bytes, not decoded structures. Coverage is good for fragmentation and field skipping, but this file does not test the compressed-packets path.
