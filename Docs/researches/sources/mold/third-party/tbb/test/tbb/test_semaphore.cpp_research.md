# Research: sources/mold/third-party/tbb/test/tbb/test_semaphore.cpp

Source group: `group-007421-43c059b4f124`
Grouped report: `Docs/researches/groups/group-007421-43c059b4f124_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_semaphore.cpp`
- Purpose: internal tests for TBB semaphore implementations, including counting semaphore, binary semaphore, and a producer/consumer pipeline built on semaphores plus atomics.
- Important symbols:
  - `using tbb::detail::r1::semaphore;` and inclusion of `../../src/tbb/semaphore.h/.cpp`: tests internal implementation directly, not just public wrappers.
  - Global `pCount` and `sBarrier`: coordinate concurrency and track active threads in critical sections.
  - `Body`: repeated `P()`/`V()` critical-section exerciser that measures wait time and records max concurrent entrants.
  - `Counter<S>` + `AddOne`: binary semaphore race test; each worker increments a shared counter `N_TIMES`.
  - `FilterBase`: producer/consumer state machine using a ring buffer (`MAX_TOKENS` slots), semaphores, and token counters.
  - `test_producer_consumer`: end-to-end correctness test for ordered token handoff and termination sentinel (`0`).
- Dependencies/configuration:
  - Includes internal source files directly, plus `dynamic_link.cpp` on Windows.
  - Uses `common/utils.h`, `spin_barrier.h`, `tbb/tick_count.h`.
  - Platform conditional for CRT warnings and Windows dynamic linking support.
- Integration role: low-level synchronization regression test for internal TBB runtime pieces.
- Risks:
  - Direct inclusion of `.cpp` files ties the test tightly to internal source layout and build model.
  - Global synchronization objects mean tests are not isolated for concurrent execution.
  - Producer/consumer protocol uses `0` as a sentinel and assumes produced payloads are strictly nonzero.
- Study notes:
  - `test_semaphore` checks the key invariant `max_count <= sem_init_cnt`, which is the real concurrency guarantee being tested.
  - `Binary semaphore` coverage is simple but important because it validates mutual exclusion by repeated increments under load.
  - The ring-buffer producer/consumer test is effectively a miniature bounded pipeline benchmark.
