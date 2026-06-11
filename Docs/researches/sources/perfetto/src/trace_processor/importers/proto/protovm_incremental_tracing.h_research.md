# Research: sources/perfetto/src/trace_processor/importers/proto/protovm_incremental_tracing.h

Source group: `group-007516-078a7a293bcb`
Grouped report: `Docs/researches/groups/group-007516-078a7a293bcb_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/protovm_incremental_tracing.h`
Declares the ProtoVM patch manager and its key maps: producer ID to sequence IDs, sequence ID to VM lists, and VM ownership. The public API is intentionally narrow and matches the three packet types the reader checks: provenance, VM registration, and patch application. Study note: this class does not parse trace semantics itself; it is a packet-rewriter that feeds a transformed `TraceBlobView` back into normal reader flow.
