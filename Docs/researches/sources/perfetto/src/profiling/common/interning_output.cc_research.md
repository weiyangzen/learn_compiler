# Research: sources/perfetto/src/profiling/common/interning_output.cc

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/profiling/common/interning_output.cc`
- Purpose: incremental emission of interned profiling metadata into trace packets.
- Important symbols: `InterningOutputTracker::WriteFixedInterningsPacket`, `WriteMap`, `WriteFrame`, string writers by logical field type, `WriteCallstack`, `ClearHistory`. Uses bitflags to permit same underlying string ID to be emitted under multiple proto fields.
- Dependencies/integration: writes pbzero `InternedData`, `Mapping`, `Frame`, and `Callstack` messages, and depends on `GlobalCallstackTrie` for callstack reconstruction.
- Risks/study notes: ordering is deliberate: mappings before frames, frames before callstacks, because trace processor relies on that. Incremental state is per-tracker; if history is cleared at the wrong time, downstream consumers need packet sequence reset semantics to remain correct.
