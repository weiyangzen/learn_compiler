# Research: sources/mold/third-party/tbb/test/tbb/test_concurrent_priority_queue.cpp

Source group: `group-007417-3e712e0dd5ae`
Grouped report: `Docs/researches/groups/group-007417-3e712e0dd5ae_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_concurrent_priority_queue.cpp`
Purpose: covers `tbb::concurrent_priority_queue` with smart pointers, padded/cache-line-sized payloads, multithreaded push/pop, exception safety, and scoped allocator behavior. Important symbols: `MyDataType` with `MyLess`, `test_parallel_push_pop`/`test_flogger` harness calls, throwing type `MyThrowingType`, `CPQExTestType`, and `test_scoped_allocator`. Dependencies: shared queue/container helpers from `common/concurrent_priority_queue_common.h` and `common/containers_common.h`; exception tests rely on `push_selector` variants from the common harness. Integration role: validates ordering and strong-enough exception guarantees across constructors, assignment, and push-like APIs for the concurrent heap implementation. Risks/study notes: the throwing-type tests are sensitive to copy behavior and queue size bookkeeping; allocator propagation support is explicitly incomplete for one commented emplace path.
