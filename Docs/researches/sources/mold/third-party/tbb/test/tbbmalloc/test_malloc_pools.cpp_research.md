# Research: sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_pools.cpp

Source group: `group-007423-1e7f1ffed35a`
Grouped report: `Docs/researches/groups/group-007423-1e7f1ffed35a_research.md`

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_pools.cpp`
- Purpose: broad behavioral test suite for TBB malloc memory pools, especially `rml::MemoryPool` creation, reset/destroy semantics, fixed-buffer pools, cross-thread ownership, granularity, leak behavior, `pool_identify`, `pool_msize`, and error paths.
- Important symbols/config: callback pairs like `getMallocMem`/`putMallocMem`, `CrossThreadGetMem`/`CrossThreadPutMem`, and `fixedBufGetMem`; global counters `liveRegions`, `putMemAll`, `getMemAll`, `getMemSuccessful`; policy knobs in `rml::MemPoolPolicy` such as `fixedSizePool`, `keepAllMemory`, and `granularity`.
- Dependencies/integration: uses TBB malloc public pool API from `tbb/scalable_allocator.h` plus harness utilities (`SpinBarrier`, `NativeParallelFor`, `LimitTLSKeysTo`). The file validates both public API and callback contract details, so it is tightly coupled to allocator region lifecycle and thread-local storage behavior.
- Risks: many tests depend on allocator internals indirectly via region counts and callback call counts, so timing/cache-policy changes can make them brittle. Some tests intentionally exhaust memory/TLS keys, so failures may be environment-sensitive rather than pure correctness regressions.
- Study notes: good entry points are `TestPoolReset`, `TestSharedPool`, `TestCrossThreadPools`, `TestFixedBufferPool`, `TestPoolKeepTillDestroy`, and `TestPoolCreation`; together they define the expected external semantics of pool callbacks and pool lifetime.
