# Research: sources/mold/third-party/tbb/test/tbb/test_concurrent_queue.cpp

Source group: `group-007417-3e712e0dd5ae`
Grouped report: `Docs/researches/groups/group-007417-3e712e0dd5ae_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_concurrent_queue.cpp`
Purpose: black-box tests for `tbb::concurrent_queue` and `tbb::concurrent_bounded_queue` over primitive types, SIMD-aligned payloads, copy failures, destructor/clear correctness, and bounded-queue capacity preservation. Important symbols: `TestQueueElements`, `TestPrimitiveTypes`, `TestVectorTypes`, `throw_element`, `TrackableItem`, `fill_and_catch`, `test_tracking_dtors_on_clear`, and the final capacity-copy/move/swap test. Dependencies: `common/vector_types.h`, allocator helpers, and `utils::NativeParallelFor`; SIMD coverage is conditional on `HAVE_m128/HAVE_m256`. Integration role: checks both throughput-facing APIs (`push`, `try_pop`, `emplace`) and lifecycle/resource correctness under exceptions and clear/dtor. Risks/study notes: there are two `TEST_CASE("Test exception in allocation")` blocks with identical names, which is worth remembering if a test runner keys solely by name.
