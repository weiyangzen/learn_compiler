# Research: sources/mold/third-party/tbb/test/common/custom_allocators.h

Source group: `group-007412-3d3897cb4fe1`
Grouped report: `Docs/researches/groups/group-007412-3d3897cb4fe1_research.md`

## `sources/mold/third-party/tbb/test/common/custom_allocators.h`
- Purpose: allocator testbed providing arena allocators, local/static counting allocators, propagation-aware allocators, and allocator-aware element types.
- Important symbols: `ArenaAllocator`, `LocalCountingAllocator`, `StaticCountingAllocator`, `StaticSharedCountingAllocator`, `AllocatorAwareData`, `PropagatingAllocator` plus aliases (`AlwaysPropagatingAllocator`, `PocmaAllocator`, etc.), and `AlwaysEqualAllocator`/`NotAlwaysEqualAllocator`.
- Dependencies/integration: includes `test.h`, TBB allocator traits, `<memory>`, `<atomic>`, and `<scoped_allocator>`; nearly every container test file relies on these types to observe allocations, propagation, equality semantics, and exception behavior.
- Risks/study notes: counters are global/static for some allocator families, so tests must reinitialize them to avoid bleed-through. `ArenaAllocator::deallocate` validates pointer provenance but does not reclaim space, which is fine for monotonic test scenarios but important when interpreting allocation-count assertions.
