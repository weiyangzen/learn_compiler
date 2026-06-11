# Research: sources/perfetto/src/trace_processor/importers/proto/proto_trace_tokenizer.cc

Source group: `group-007516-078a7a293bcb`
Grouped report: `Docs/researches/groups/group-007516-078a7a293bcb_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/proto_trace_tokenizer.cc`
Small implementation file for gzip decompression used by `ProtoTraceTokenizer` when a `TracePacket` contains `compressed_packets`. `Decompress` resets the reusable `GzipDecompressor`, accumulates extracted bytes into a `std::vector<uint8_t>`, then wraps them in a copied `TraceBlob`. Main risk is memory/copy overhead for large compressed payloads because decompression is fully materialized before packet iteration.
