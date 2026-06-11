# Research: sources/perfetto/src/perfetto_cmd/packet_writer.cc

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/perfetto_cmd/packet_writer.cc`
- Purpose: serializes `TracePacket` slices into trace-stream-on-disk format.
- Important symbols: template `GetPreamble<...>()` writes protobuf field tag + length varints for `Trace.packet`; `PacketWriter::~PacketWriter()` flushes the `FILE*`; `WritePacket` emits preamble then packet slices.
- Dependencies/integration: depends on protozero varint helpers and `protos::pbzero::Trace::kPacketFieldNumber`; used by `perfetto_cmd` readback when traced returns packet streams instead of writing the file itself.
- Risks/study notes: write path assumes `FILE*` remains valid for writer lifetime and does not retry partial `fwrite` failures; destructor flushes but does not surface flush errors.
