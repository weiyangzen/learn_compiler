# Research: sources/perfetto/src/trace_processor/importers/proto/statsd_module.cc

Source group: `group-007516-078a7a293bcb`
Grouped report: `Docs/researches/groups/group-007516-078a7a293bcb_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/statsd_module.cc`
`StatsdModule` is a proto importer module for `TracePacket.statsd_atom`: during tokenization it explodes one wrapper packet into one synthetic packet per atom with an explicit timestamp, and during parsing it converts the atom into a slice on a dedicated “Statsd Atoms” track with args derived from descriptors. Important symbols are `ParseGenericEvent` for lossy fallback decoding, descriptor loading via `kAtomsDescriptor`, cached atom names, and `blob_packet_writer` packet forging. Risks are descriptor dependence, intentionally lossy fallback typing for unknown atoms, and the strong assumption in `ParseTracePacketData` that tokenization already normalized each packet to exactly one atom.
