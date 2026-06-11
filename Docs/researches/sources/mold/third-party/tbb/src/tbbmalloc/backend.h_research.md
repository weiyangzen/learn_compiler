# Research: sources/mold/third-party/tbb/src/tbbmalloc/backend.h

Source group: `group-007410-6bb26073f700`
Grouped report: `Docs/researches/groups/group-007410-6bb26073f700_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc/backend.h`
- Purpose: declares the backend allocator’s data model, synchronization helpers, bin structures, region metadata, and public backend API used by the rest of tbbmalloc.
- Important symbols: `BackendSync`, `CoalRequestQ`, `MemExtendingSema`, `MemRegionType`, `MemRegionList`, `Backend`, `Backend::Bin`, `Backend::IndexedBins`, `UsedAddressRange`, `MaxRequestComparator`.
- Configuration/constants: binned range is `[8 KiB, 1 MiB]` on small pages and up to `4 MiB` with huge pages; `freeBinsStep` comes from `LargeObjectCache`; `numOfSlabAllocOnMiss = 2`; `HUGE_BIN` is the overflow bin for large retained blocks.
- Dependencies: requires `tbbmalloc_internal.h` first; assumes externally defined types like `Backend`, `FreeBlock`, `LargeMemoryBlock`, `ExtMemoryPool`, `LargeObjectCache`, `BitMaskMin`, `MallocMutex`.
- Integration role: exposes the boundary between frontend/local caches and raw-memory management. The public methods (`getSlabBlock`, `getLargeBlock`, `returnLargeObject`, `setRecommendedMaxSize`, `clean`, `remap`) are the main hooks used elsewhere.
- Risks: many objects are specified as zero-initialized-only (`BackendSync`, `CoalRequestQ`, semaphore-style fields); misuse outside that assumption would break atomics/locks. The header encodes binning and release policy thresholds, so ABI/behavior changes here affect fragmentation and cache interaction globally.
- Study notes: the header is the best map of subsystem responsibilities. Read `sizeToBin`, `toAlignedBin`, and the nested helper classes before diving into `backend.cpp`.
