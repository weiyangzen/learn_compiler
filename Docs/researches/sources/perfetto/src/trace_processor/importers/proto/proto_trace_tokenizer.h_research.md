# Research: sources/perfetto/src/trace_processor/importers/proto/proto_trace_tokenizer.h

Source group: `group-007516-078a7a293bcb`
Grouped report: `Docs/researches/groups/group-007516-078a7a293bcb_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/proto_trace_tokenizer.h`
Implements the hot-path chunked protobuf tokenizer as a header template so callers can supply a packet callback; it incrementally parses top-level `Trace.packet` fields, skips non-packet fields by wire type, reassembles split headers/payloads via `TraceBlobViewReader`, and recursively emits packets from `compressed_packets`. Important configuration/constants are `kTracePacketTag`, the header size bounds, and the expectation that gzip support may be absent at build time. Integration-wise this is the first boundary between raw bytes and trace semantics; risks are strict corruption handling, dependence on correct top-level wire encoding, and compressed-packet parsing that assumes nested data is a sequence of length-delimited `TracePacket`s.
