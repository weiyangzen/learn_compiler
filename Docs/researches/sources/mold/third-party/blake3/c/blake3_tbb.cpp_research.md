# Research: sources/mold/third-party/blake3/c/blake3_tbb.cpp

Source group: `group-007388-0470e2238b37`
Grouped report: `Docs/researches/groups/group-007388-0470e2238b37_research.md`

## `sources/mold/third-party/blake3/c/blake3_tbb.cpp`
- Purpose: bridges BLAKE3 subtree compression to oneTBB parallel execution.
- Important symbols: `blake3_compress_subtree_wide_join_tbb` takes two subtree jobs plus shared key/flags and either runs them serially or via `oneapi::tbb::parallel_invoke`. `static_assert(TBB_USE_EXCEPTIONS == 0)` requires exceptions-disabled TBB.
- Dependencies: `oneapi/tbb/parallel_invoke.h` and internal API from `blake3_impl.h`, especially `blake3_compress_subtree_wide`.
- Integration role: optional parallel subtree join path used when `BLAKE3_USE_TBB` is enabled and runtime `use_tbb` is true.
- Risks: lambdas capture output pointers by value and write through them concurrently to distinct destinations; that is fine here but depends on caller discipline. The file assumes no C++ exceptions in both build config and TBB.
- Study notes: the serial fallback exactly mirrors the parallel branches, so this file is mainly scheduling glue rather than hashing logic.
