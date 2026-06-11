# Research: sources/perfetto/protos/perfetto/trace/perfetto/trace_provenance.proto

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/perfetto/trace_provenance.proto`
Compact schema describing which producers/sequences wrote into which trace buffers. `TraceProvenance` nests `Buffer` and `Sequence`, with sequence ids matching `TracePacket.trusted_packet_sequence_id`. Useful for post-hoc packet provenance and debugging buffer ownership in merged traces.
