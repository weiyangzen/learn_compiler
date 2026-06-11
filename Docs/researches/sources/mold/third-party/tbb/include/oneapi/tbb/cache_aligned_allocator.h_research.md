# Research: sources/mold/third-party/tbb/include/oneapi/tbb/cache_aligned_allocator.h

Source group: `group-007399-430d426cc0e4`
Grouped report: `Docs/researches/groups/group-007399-430d426cc0e4_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/cache_aligned_allocator.h`
- Purpose: allocator and PMR resource wrappers that force cache-line-aligned allocations to reduce false sharing.
- Important symbols: exported low-level hooks `r1::cache_aligned_allocate/deallocate/cache_line_size`; template `cache_aligned_allocator<T>`; optional `cache_aligned_resource` for `std::pmr`.
- Dependencies: `_utils.h`, `_namespace_injection.h`, `<memory_resource>` when available; runtime allocation helpers in namespace `r1`.
- Integration role: default allocator for several TBB containers and a public utility for user data structures that benefit from cache alignment.
- Risks: PMR wrapper stores the original base pointer in a header immediately before the aligned result, so correctness depends on alignment/size bookkeeping; `max_size()` depends on runtime cache-line size; old allocator-traits compatibility code remains for broken standard libraries.
- Study notes: `correct_alignment` promotes requested alignment to at least cache-line size; equality is always true for allocator instances.
