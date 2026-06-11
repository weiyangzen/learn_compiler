# Research: sources/mold/third-party/tbb/test/common/concurrency_tracker.h

Source group: `group-007412-3d3897cb4fe1`
Grouped report: `Docs/researches/groups/group-007412-3d3897cb4fe1_research.md`

## `sources/mold/third-party/tbb/test/common/concurrency_tracker.h`
- Purpose: runtime helpers to measure observed parallelism and verify exact/upper-bounded worker concurrency in tests.
- Important symbols: global `ctInstantParallelism`, `ctPeakParallelism`, and thread-local `ctNested`; `ConcurrencyTracker` is RAII that increments only for outermost nested use on a thread. `ExactConcurrencyLevel` uses `SpinBarrier`, `tbb::parallel_for`, `myActiveBodyCnt`, `myUniqueThreadsCnt`, and `myEpoch` to validate exact or bounded concurrency.
- Dependencies/integration: depends on local test macros/utilities plus `oneapi/tbb/parallel_for.h`; intended for scheduler/partitioner tests that need hard assertions about how many tasks ran simultaneously.
- Risks/study notes: shared static/thread-local state means tests must call `Reset()` only when idle; `Serialize` mode exists to avoid interference between simultaneous blocking checks. The namespace closes as `// namespace Harness` but opens as `namespace utils`, so consumers should trust the actual namespace token, not the comment.
