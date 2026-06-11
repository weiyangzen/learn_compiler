# Research: sources/mold/third-party/tbb/test/tbb/test_concurrent_queue_whitebox.cpp

Source group: `group-007417-3e712e0dd5ae`
Grouped report: `Docs/researches/groups/group-007417-3e712e0dd5ae_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_concurrent_queue_whitebox.cpp`
Purpose: white-box wraparound regression for internal concurrent queue counters. Important symbols: `FloggerBody`, `test_flogger_help`, and direct mutation of `q.my_queue_representation->{head_counter,tail_counter,array[*].head_counter,array[*].tail_counter}` after redefining `private`/`protected` as public. Dependencies: `common/inject_scheduler.h`, `tbb/concurrent_queue.h`, and internal knowledge of queue page sizing via `items_per_page` and `n_queue`. Integration role: forces near-overflow state and then runs parallel push/pop traffic to ensure counter wraparound does not corrupt emptiness or stall progress. Risks/study notes: this is intentionally ABI-fragile and tied to internal layout; any representation change will break the test even if public behavior is still correct.
