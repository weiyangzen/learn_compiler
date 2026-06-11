# Research: sources/mold/third-party/tbb/test/conformance/conformance_concurrent_priority_queue.cpp

Source group: `group-007414-72e1ba9548ad`
Grouped report: `Docs/researches/groups/group-007414-72e1ba9548ad_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_concurrent_priority_queue.cpp`
- Purpose: comprehensive tests for `concurrent_priority_queue` covering constructors, assignment, clear/swap, serial and parallel push/pop, move semantics, allocator-aware move behavior, `emplace`, CTAD, allocator traits, and comparisons.
- Important symbols/config: `MoveOperationTrackerBase` counts copy/move special member usage; `CPQSrcFixture` seeds queues for move tests; `LessA` asserts against unintended comparator default construction; `test_move_support_in_push_pop` and `test_concurrent` are key behavioral tests.
- Dependencies: `common/concurrent_priority_queue_common.h` provides generic push/pop stress tests; other common headers supply initializer-list, move-support, allocator-traits, and comparison helpers.
- Integration role: validates the priority queue both as a concurrent data structure and as an STL-like container with allocator/comparator correctness and modern C++ construction semantics.
- Risks/study notes: the move tests distinguish “steal” moves from per-element moves based on allocator compatibility; this is important for ABI/performance expectations. Ordering checks rely on repeated `try_pop` producing descending priority under `std::less`.
