# Research: sources/perfetto/src/perfetto_cmd/packet_writer.h

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/perfetto_cmd/packet_writer.h`
- Purpose: small wrapper around `FILE*` for writing one or many `TracePacket`s.
- Important symbols: `PacketWriter(FILE*)`, `WritePackets`, `WritePacket`.
- Dependencies/integration: consumes `perfetto::TracePacket` from tracing core and is embedded as `std::optional<PacketWriter>` inside `PerfettoCmd`.
- Risks/study notes: lifetime is manual and non-owning; method declaration names the parameter `packets` in singular `WritePacket`, a cosmetic inconsistency only.
