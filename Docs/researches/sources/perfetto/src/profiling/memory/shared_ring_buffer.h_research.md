# Research: sources/perfetto/src/profiling/memory/shared_ring_buffer.h

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/shared_ring_buffer.h`
- Purpose: declares the ring buffer API, its metadata ABI, stats surface, and lock/error helpers.
- Important symbols/config: `Buffer`, `Stats`, `ErrorState`, `MetadataPage`, `Create/Attach`, `AcquireLock`, `InfiniteBufferForTesting`, `static_assert(sizeof(MetadataPage) == 144)`.
- Dependencies/integration: uses `PERFETTO_CROSS_ABI_ALIGNED` from `util.h`, `ScopedSpinlock`, and `base::ScopedFile`; explicitly designed for cross-ABI shared memory.
- Risks/study notes: comments emphasize that the peer may mutate shared memory without holding the lock, so every access pattern is defensive; `size_` can be lied about in tests via `InfiniteBufferForTesting`, which is useful for fuzzing edge cases.
