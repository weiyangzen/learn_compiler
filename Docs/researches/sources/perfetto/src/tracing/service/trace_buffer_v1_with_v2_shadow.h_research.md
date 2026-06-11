# Research: sources/perfetto/src/tracing/service/trace_buffer_v1_with_v2_shadow.h

Source group: `group-007556-8572ba19b71e`
Grouped report: `Docs/researches/groups/group-007556-8572ba19b71e_research.md`

## `sources/perfetto/src/tracing/service/trace_buffer_v1_with_v2_shadow.h`
Purpose: public declaration of the temporary dual-buffer shadow wrapper used to compare `TraceBufferV2` against legacy `TraceBufferV1`.

Important symbols/configuration:
- `TraceBufferV1WithV2Shadow : public TraceBuffer` exposes normal buffer APIs while delegating reads to V1 and shadowing writes to both implementations.
- `buf_type()` returns `kV1WithV2Shadow`, so callers can distinguish this mode.
- `packet_hashes_` is an append-only `FlatHashMap<uint64_t, HashPacketCounts>` keyed by precomputed packet hash.
- Patch stats are tracked separately: `patches_attempted_`, `v1_patches_succeeded_`, `v2_patches_succeeded_`.

Dependencies:
- Base buffer abstraction: `src/tracing/service/trace_buffer.h`.
- Perfetto hash map utilities.
- Forward declaration of `TracePacket`; concrete V1/V2 types remain hidden in the implementation.

Integration role:
- Documents the shadow algorithm explicitly: write/patch both, eagerly read/hash V2 on `BeginRead`, hash V1 as caller drains packets, and surface comparison data via `stats()`.
- Keeps compatibility at the `TraceBuffer` interface level, making it swappable wherever a buffer implementation is chosen.

Risks:
- Header comments explicitly mark it temporary; downstream code should avoid depending on long-term API stability.
- `kSeenInV1` and `kSeenInV2` constants are declared but unused in the visible implementation, suggesting earlier bitset logic or future cleanup.
- `mutable TraceStats::BufferStats stats_` means `stats()` has side effects on cached state despite being `const`.

Study notes:
- This header is mainly architecture documentation for the shadow-mode experiment.
- Key design choice: comparison is observational only; externally returned data is always V1.
- Memory overhead is inherently near 2x buffer storage plus hash bookkeeping.
