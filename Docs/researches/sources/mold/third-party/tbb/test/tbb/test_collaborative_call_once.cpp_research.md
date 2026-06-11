# Research: sources/mold/third-party/tbb/test/tbb/test_collaborative_call_once.cpp

Source group: `group-007417-3e712e0dd5ae`
Grouped report: `Docs/researches/groups/group-007417-3e712e0dd5ae_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_collaborative_call_once.cpp`
Purpose: exercises `tbb::collaborative_call_once` and `tbb::collaborative_once_flag` across serial loops, `parallel_for`, raw `std::thread`s, exception paths, arenas, and a recursive Fibonacci memoization example. Important symbols: `increment_functor`, `sum_functor`, `move_only_type`, helpers `call_once_in_for_loop` / `call_once_in_parallel_for` / `call_once_threads`, exception type `call_once_exception`, and `collaborative_recursive_fib`. Dependencies: public TBB headers plus test utilities like `SpinBarrier`, `NativeParallelFor`, `ConcurrencyTracker`, and the GCC pack-workaround via `tbb::detail::d0::save_pack/call`. Integration role: validates once-only semantics, flag reusability after placement-new reset, move-only argument forwarding, exception state reset, cross-arena collaboration, and nested parallel help. Risks/study notes: several checks are race-sensitive stress tests gated by `EMSCRIPTEN`, sanitizer, platform width, and `TBB_USE_EXCEPTIONS`; the test intentionally touches internal constants like `tbb::detail::d0::max_nfs_size`.
