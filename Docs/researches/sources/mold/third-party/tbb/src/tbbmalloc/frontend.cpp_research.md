# Research: sources/mold/third-party/tbb/src/tbbmalloc/frontend.cpp

Source group: `group-007410-6bb26073f700`
Grouped report: `Docs/researches/groups/group-007410-6bb26073f700_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc/frontend.cpp`
- Purpose: implements the public malloc/free/realloc/aligned/pool APIs, thread-local small-object allocation, bootstrap/startup allocation, thread shutdown handling, initialization, and object recognition/validation.
- Important symbols: `MemoryPool`, `TLSData`, `Block`, `Bin`, `FreeBlockPool`, `LocalLOC`, `BootStrapBlocks`, `ThreadId`, `internalPoolMalloc/free`, `allocateAligned`, `reallocAligned`, `isLargeObject`, `isSmallObject`, `doInitialization`, exported `scalable_*` and `pool_*` functions.
- Configuration/macros: platform split via `USE_PTHREAD`/`USE_WINTHREAD`; recursion support via `MALLOC_CHECK_RECURSION`; optional `USE_INTERNAL_TID`; `FREELIST_NONBLOCKING` enables atomic public free lists; `MALLOC_ZONE_OVERLOAD_ENABLED`, `COLLECT_STATISTICS`, `MALLOC_TRACE`, `__TBB_SOURCE_DIRECTLY_INCLUDED` all change behavior.
- Dependencies: heavily depends on `tbbmalloc_internal.h`, backend APIs, backreference APIs, large-object cache, TBB environment/ITT helpers, TLS APIs, and platform threading primitives.
- Integration role: this is the allocator’s main entry layer. Small allocations stay mostly thread-local in `Block`/`Bin`; large allocations route through `LargeObjectCache` and backend; user-created pools reuse the same machinery with different raw alloc/free policies.
- Risks: many hot paths rely on subtle ownership invariants (`tlsPtr`, `ownerTid`, `nextPrivatizable`, `publicFreeList`). Pointer recognition for safer APIs intentionally probes memory and uses SEH/guards to tolerate foreign pointers, which is security- and correctness-sensitive. Shutdown paths coordinate TLS destructors, pool lists, and library unload races; those are historically fragile areas.
- Study notes: read in layers: initialization and pool creation, then small-object path (`internalPoolMalloc` + `Block`/`Bin`), then large/aligned path (`getFromLLOCache`, `allocateAligned`), then shutdown/safer APIs. `Block` header layout and bin sizing constants are key to understanding slab behavior.
