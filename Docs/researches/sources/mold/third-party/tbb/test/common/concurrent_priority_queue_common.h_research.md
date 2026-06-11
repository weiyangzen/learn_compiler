# Research: sources/mold/third-party/tbb/test/common/concurrent_priority_queue_common.h

Source group: `group-007412-3d3897cb4fe1`
Grouped report: `Docs/researches/groups/group-007412-3d3897cb4fe1_research.md`

## `sources/mold/third-party/tbb/test/common/concurrent_priority_queue_common.h`
- Purpose: constructor/API/concurrency test helpers for `tbb::concurrent_priority_queue`.
- Important symbols: `equality_comparison_helpers::toVector`, `QueuePushHelper`, `examine`, `type_tester`, `LessForSmartPointers`, and concurrent stress bodies `FillBody`, `EmptyBody`, `FloggerBody`; global `MAX_ITER`, `push_selector_variants`, and atomic `counter`.
- Dependencies/integration: uses TBB queue and blocked-range headers plus common test utilities; intended to validate ordering after `try_pop`, constructor overloads, move-only element handling, and push/pop races.
- Risks/study notes: `push_selector` rotates among `push`, rvalue `push`, and `emplace`, so failures may isolate forwarding paths rather than heap logic. `EmptyBody` checks monotonic pop order under concurrent consumers using the comparator’s inverse expectation.
