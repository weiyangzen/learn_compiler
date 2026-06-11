# Research: sources/mold/third-party/tbb/src/tbbmalloc/large_objects.cpp

Source group: `group-007410-6bb26073f700`
Grouped report: `Docs/researches/groups/group-007410-6bb26073f700_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc/large_objects.cpp`
- Purpose: implements the large-object cache (LOC), including per-size-bin caching, aging/cleanup heuristics, aggregator-based serialized bin operations, and backend interaction for large allocations.
- Important symbols: `LargeObjectCache`, `LargeObjectCacheImpl<Props>`, nested `CacheBin`, `CacheBinFunctor`, `CacheBinOperation`, `OpGet/PutList/Clean*`, `ExtMemoryPool::mallocLargeObject/freeLargeObject/hardCachesCleanup/softCachesCleanup/remap`.
- Configuration/behavior: cache range is split into “large” and “huge” classes via template props; `hugeSizeThreshold` is configurable via env var `TBB_MALLOC_SET_HUGE_SIZE_THRESHOLD` or API; cleanup frequency is time-based using a monotonically increasing cache time.
- Dependencies: uses `tbbmalloc_internal.h`, TBB environment accessors, backend large-block allocation/return, `BackRefIdx` creation/removal, `MallocAggregatedOperation` infrastructure, and pool-wide cache-cleanup flags.
- Integration role: sits between frontend large-object requests and backend raw-region allocation. It caches `LargeMemoryBlock`s for reuse, coordinates periodic cleanup, and updates backend/cache accounting during allocation, free, and remap.
- Risks: the aggregator preprocessing/merge logic is nontrivial and correctness-critical; it coalesces multiple GET/PUT/CLEAN/USED_SIZE operations into one serialized pass. Aging logic (`ageThreshold`, `lastCleanedAge`, `lastGet`) affects memory retention and may be hard to reason about under time overflow, though debug checks acknowledge wraparound. Cleanup ordering matters: local caches and orphaned blocks are drained before LOC/backend cleanup.
- Study notes: understand three levels: per-thread `LocalLOC` in `frontend.cpp`, global LOC bins here, and backend regions in `backend.cpp`. The cache stores exact-size bins, not best-fit ranges, and first release of some sizes may bypass caching to seed aging heuristics.
