# Research: sources/mold/third-party/tbb/src/tbbmalloc/large_objects.h

Source group: `group-007411-c2a27e2c76eb`
Grouped report: `Docs/researches/groups/group-007411-c2a27e2c76eb_research.md`

## `sources/mold/third-party/tbb/src/tbbmalloc/large_objects.h`
Purpose: declares the large/huge object cache used by `tbbmalloc`, split into arithmetic large bins and geometric huge bins. Key symbols: `CacheBinOperationType/Status`, `LargeBinStructureProps`, `HugeBinStructureProps`, `LargeObjectCacheProps`, `LargeObjectCacheImpl`, inner `CacheBin`, and top-level `LargeObjectCache`. Dependencies: allocator internals such as `LargeMemoryBlock`, `ExtMemoryPool`, `MallocAggregator`, `BitMaskMax`, `alignUp`, `BitScanRev`, `Log2`, `MALLOC_ASSERT`. Integration role: per-pool cache for exact-fit reuse, age-based cleanup, threshold tuning, and separate handling for “huge” objects. Risks/study notes: many methods assume zero-initialized storage instead of constructors; heavy use of relaxed atomics means correctness depends on higher-level synchronization/aggregator behavior; binning is strict about aligned sizes; logical time overflow is explicitly tolerated but worth tracing in implementation files.
