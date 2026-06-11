# Research: sources/perfetto/src/trace_processor/importers/proto/blob_packet_writer.cc

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/blob_packet_writer.cc`
Implements a zero-copy `TracePacket` serializer backed by reusable 4 MB `TraceBlob` slabs. `BeginPacket` resets protozero writer state into the current slab, `EndPacket` finalizes and either returns a view into the slab or stitches multi-slab packets into a contiguous blob, and `GetNewBuffer` allocates overflow slabs when protozero requests more space. Dependencies are protozero root/scattered writer types plus `TraceBlob`/`TraceBlobView`. Risks: cross-slab packets fall back to `memcpy`; correctness depends on `slices_` and `packet_start_ptr_` bookkeeping staying aligned with protozero `write_ptr()`.
