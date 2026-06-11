# Research: sources/mold/third-party/tbb/src/tbbmalloc/backend.cpp

Source group: `group-007410-6bb26073f700`
Grouped report: `Docs/researches/groups/group-007410-6bb26073f700_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc/backend.cpp`
- Purpose: implements the backend allocator that acquires/releases raw regions, splits and coalesces free blocks, manages region lifetime, and serves slab-aligned or large-object blocks to higher layers.
- Important symbols: `Backend::allocRawMem/freeRawMem`, `GuardedSize`, `FreeBlock`, `MemRegion`, `BackendSync::waitTillBlockReleased`, `CoalRequestQ`, `IndexedBins`, `splitBlock`, `genericGetBlock`, `addNewRegion`, `doCoalesc`, `scanCoalescQ`, `remap`.
- Configuration/macros: `USE_DEFAULT_MEMORY_MAPPING` selects `MapMemory.h`; `CHECK_ALLOCATION_RANGE` enables `UsedAddressRange`; `MALLOC_DEBUG` adds overflow/consistency asserts; `BACKEND_HAS_MREMAP` enables in-place large-object growth; huge-page behavior depends on external `hugePages`.
- Dependencies: relies on `tbbmalloc_internal.h` for core types/macros, `MapMemory/UnmapMemory` for OS pages, `ExtMemoryPool` policy callbacks for user/fixed pools, and backreference helpers when returning large objects.
- Integration role: this is the central shared allocator beneath per-thread slabs and large-object caches. `frontend.cpp` requests slab blocks and large blocks through it; `large_objects.cpp` and cleanup paths drive cache release back into these bins/regions.
- Risks: concurrency is intricate and depends on per-block state transitions in `GuardedSize`; failures in `blockConsumed/blockReleased` pairing or bin removal ordering would corrupt free lists. `doCoalesc` has several rollback paths and delayed-queue fallbacks that are correctness-sensitive under races. Region release is disabled for fixed pools and policy-gated for user pools, so memory retention depends heavily on `ExtMemoryPool` settings.
- Study notes: follow the lifecycle `addNewRegion -> startUseBlock -> splitBlock -> genericPutBlock -> doCoalesc`; understand the distinction between slab-aligned vs large-block bins; note that `sizeTmp` is temporary state while blocks are out of bins or mid-coalescing.
