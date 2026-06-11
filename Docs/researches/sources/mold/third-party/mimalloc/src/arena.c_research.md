# Research: sources/mold/third-party/mimalloc/src/arena.c

Source group: `group-007391-2a13c1db9923`
Grouped report: `Docs/researches/groups/group-007391-2a13c1db9923_research.md`

## `sources/mold/third-party/mimalloc/src/arena.c`
- Implements shared “arena” management: reserving large OS regions, carving them into `MI_ARENA_BLOCK_SIZE` blocks, concurrent bitmap-based allocation/free, delayed purging, debug inspection, and huge-page reservation APIs.
- Important symbols include private `mi_arena_t`, `_mi_arena_alloc_aligned`, `_mi_arena_free`, `mi_manage_os_memory_ex`, `mi_reserve_os_memory_ex`, purge helpers, and huge-page reservation entry points.
- Dependencies are on bitmap primitives, OS allocation/commit/purge APIs, options, stats, and the abandonment code pulled in from `arena-abandon.c`.
- Integration role is the allocator’s coarse-grained backing store for large objects and reserved memory pools. Normal segment allocation can come from arenas instead of direct OS mappings, and arenas also host externally managed memory.
- Risks/study notes: this is one of the main concurrent subsystems. State is split across multiple bitmaps (`inuse`, `dirty`, `committed`, `purge`, `abandoned`), so bugs can manifest as stale commit tracking, double-free detection failures, or missed purges. `MI_ARENA_BLOCK_SIZE` is tied directly to `MI_SEGMENT_SIZE`, so header-level geometry changes cascade here.
