# Research: sources/mold/third-party/tbb/include/oneapi/tbb/combinable.h

Source group: `group-007399-430d426cc0e4`
Grouped report: `Docs/researches/groups/group-007399-430d426cc0e4_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/combinable.h`
- Purpose: lightweight public wrapper for per-thread storage with optional reduction across thread-local values.
- Important symbols: `combinable<T>` over `enumerable_thread_specific<T, cache_aligned_allocator<T>, ets_no_key>`; methods `local`, `clear`, `combine`, `combine_each`.
- Dependencies: `enumerable_thread_specific.h`, `cache_aligned_allocator.h`.
- Integration role: user-facing convenience API for thread-local accumulation patterns in parallel algorithms.
- Risks: behavior is almost entirely delegated to ETS internals; copying/moving semantics are not surfaced here, so users need to understand ETS behavior from the underlying type.
- Study notes: the class is intentionally tiny; the notable design choice is default cache-aligned allocation for per-thread slots.
