# Research: sources/mold/third-party/tbb/include/oneapi/tbb/concurrent_unordered_set.h

Source group: `group-007400-501654c55fd9`
Grouped report: `Docs/researches/groups/group-007400-501654c55fd9_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/concurrent_unordered_set.h`
- Purpose: public oneTBB wrapper that instantiates unordered concurrent set semantics on top of `detail::d2::concurrent_unordered_base`. It defines both unique-key and multi-key variants without adding storage logic itself.
- Important symbols: `concurrent_unordered_set_traits` maps `key_type` and `value_type` to the same `Key`, exposes `hash_compare_type`, and toggles `allow_multimapping`. `concurrent_unordered_set` and `concurrent_unordered_multiset` mostly re-export base typedefs and constructors. `merge(...)` overloads delegate to `internal_merge` across set/multiset combinations.
- Configuration/details: C++17 deduction guides are guarded by `__TBB_CPP17_DEDUCTION_GUIDES_PRESENT`, with SFINAE filtering for iterator/allocator/hash ambiguity. There is an Apple Clang 10-specific explicit deduction guide workaround.
- Dependencies: relies directly on `_concurrent_unordered_base.h`, namespace injection support, and `tbb_allocator.h`.
- Integration role: this is the ABI-facing container header users include; behavior, memory ordering, and bucket/list mechanics all live in `_concurrent_unordered_base.h`.
- Risks: almost all correctness depends on the base implementation; `merge` is only as safe as `internal_merge`, and the exposed API makes no extra safety checks. Deduction guides are dense and compiler-sensitive.
- Study notes: read this header mainly as API shaping. The real data structure and concurrency model are in `_concurrent_unordered_base.h`.
