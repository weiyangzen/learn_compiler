# Research: sources/perfetto/include/perfetto/ext/base/small_vector.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/small_vector.h`
Purpose: vector-like container with inline storage then heap growth. Important symbols: `SmallVector<T, kSize>`, move/copy constructors, `emplace_back`, `pop_back`, `clear`, and internal `Grow()` using aligned allocation. Dependencies/integration: uses Perfetto alloc helpers and manual object lifetime management. Risks/study: non-trivial container code means move/destruction semantics matter; growth destroys old elements after moving, and there is no shrink-to-inline path after heap allocation.
