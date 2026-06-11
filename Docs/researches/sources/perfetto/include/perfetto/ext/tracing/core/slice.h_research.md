# Research: sources/perfetto/include/perfetto/ext/tracing/core/slice.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/tracing/core/slice.h`
Simple ownership-capable memory slice used to represent whole or partial `TracePacket` payloads. `Slice::Allocate` and `TakeOwnership` provide owned storage, while the plain constructor is non-owning; `Slices` is just `std::vector<Slice>`. Main risk is ownership ambiguity across call sites because `start` is public and the type allows both borrowed and owned memory.
