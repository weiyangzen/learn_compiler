# Research: sources/perfetto/src/tracing/service/trace_buffer_v1_with_v2_shadow.cc

Source group: `group-007556-8572ba19b71e`
Grouped report: `Docs/researches/groups/group-007556-8572ba19b71e_research.md`

## `sources/perfetto/src/tracing/service/trace_buffer_v1_with_v2_shadow.cc`
Purpose: temporary comparison wrapper that mirrors all writes into both `TraceBufferV1` and `TraceBufferV2`, returns V1 read results, and records packet-level agreement stats to validate V2 rollout.

Important symbols/configuration:
- `kMaxPacketHashes = 1000000` bounds comparison memory; after that, V2 hashing stops and stats become incomplete by design.
- `ComputePacketHash()` hashes packet slice bytes plus trusted `producer_id` and `writer_id`; `ClientIdentity`/UID are not part of the comparison key.
- `IncrementWithSaturation()` stores per-hash counts in `uint16_t`, preventing overflow but capping multiplicity accuracy.
- `TryPatchChunkContents()` returns V1’s result while separately counting V1/V2 patch success.

Dependencies:
- Concrete buffers: `TraceBufferV1`, `TraceBufferV2`.
- Hashing: `base::MurmurHashCombiner`, `FlatHashMap`.
- Packet API: `TracePacket`, `TraceBuffer::PacketSequenceProperties`.

Integration role:
- Shadow mode lets production or test traffic exercise V2 without changing externally visible readback behavior.
- `BeginRead()` eagerly drains V2 into hash counts, then `ReadNextTracePacket()` incrementally records V1 hashes; `stats()` augments V1 stats with shadow comparison fields.

Risks:
- Comparison is multiset-based by hash, not a strict sequence diff; ordering mismatches can be hidden if packet multisets match.
- Hash collisions are possible, though likely rare; they would underreport divergence.
- V2 is fully drained at `BeginRead()`, so shadow cost is front-loaded and potentially high for large buffers.
- Returning V1’s patch result means caller-visible behavior may differ from V2 internal success/failure until shadow stats are inspected.

Study notes:
- This file is rollout instrumentation, not a new buffer algorithm.
- The most important contract is that shadow stats are derived lazily in `stats()` from accumulated packet-hash counts and patch counters.
- Clone intentionally preserves patch counters but resets comparison state, so cloned snapshots are fresh observers, not continuity-preserving diff sessions.
