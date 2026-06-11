# Research: sources/mold/third-party/tbb/include/oneapi/tbb/concurrent_priority_queue.h

Source group: `group-007399-430d426cc0e4`
Grouped report: `Docs/researches/groups/group-007399-430d426cc0e4_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/concurrent_priority_queue.h`
- Purpose: thread-safe priority queue using an aggregator to batch pushes/pops and a vector-backed heap with a deferred-heapify region.
- Important symbols: `concurrent_priority_queue<T, Compare, Allocator>`; internal `cpq_operation`, `handle_operations`, `heapify`, `reheap`; `mark` splits heapified vs newly appended elements.
- Dependencies: `_aggregator.h`, allocator/range/container helpers, `cache_aligned_allocator`, STL `vector`, functional/type-traits.
- Integration role: public concurrent container for priority-ordered work queues.
- Risks: `size()`/`empty()` are explicitly raciness-prone observational methods; many operations can throw `bad_alloc`; correctness depends on aggregator serialization and the `mark` invariant.
- Study notes: first pass handles cheap pushes and opportunistic pops from the unheapified tail, second pass does full heap pops, then leftover appended elements are heapified in batch.
