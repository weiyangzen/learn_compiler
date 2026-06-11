# Research: sources/mold/third-party/tbb/test/conformance/conformance_concurrent_vector.cpp

Source group: `group-007415-132c0bac2a82`
Grouped report: `Docs/researches/groups/group-007415-132c0bac2a82_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_concurrent_vector.cpp`
- Purpose: broad conformance/stress suite for `oneapi::tbb::concurrent_vector`, covering iterator semantics, resizing/capacity, copy/move/allocator behavior, concurrent growth APIs, exception safety, initializer lists, CTAD, comparisons, and move-only element support.
- Important symbols/config: `N = 8192`; core helpers include `TestSequentialFor`, `TestResizeAndCopy`, `TestCapacity`, `TestExceptions`, `TestConcurrentGrowBy`, `TestConcurrentGrowToAtLeastImpl`, and `c_vector_type` traits for shared move/allocator test utilities; exception blocks are guarded by `TBB_USE_EXCEPTIONS`, comparison tests by `__TBB_TEST_CPP20_COMPARISONS`.
- Dependencies/integration: pulls in many shared test modules (`state_trackable`, `container_move_support`, `custom_allocators`, `test_comparisons`, etc.) plus TBB runtime pieces (`parallel_for`, `global_control`, `tick_count`); it is one of the main integration tests for segmented-storage/vector growth invariants under concurrency.
- Risks/study notes: this file encodes many subtle guarantees about partially initialized segments, `grow_by`/`push_back` state transitions, allocator accounting, and failure rollback; several TODOs indicate incomplete exception-path checks (`bad_last_alloc`, duplication cleanup, split tests), so failures may expose evolving implementation details rather than stable API misunderstandings.
