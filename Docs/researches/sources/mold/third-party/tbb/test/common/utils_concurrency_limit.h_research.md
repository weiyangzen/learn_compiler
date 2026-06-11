# Research: sources/mold/third-party/tbb/test/common/utils_concurrency_limit.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/utils_concurrency_limit.h`
Platform-specific helpers for choosing/test-driving concurrency levels and affinity. It exposes `concurrency_range`, process/thread affinity limiters, per-thread pinning (`thread_pinner`, `pinning_observer`), and Unix thread-priority probes/guards. Dependencies include TBB task arena/observer/ETS plus extensive OS APIs; risk is high portability sensitivity and privileged-operation failure for affinity/priority changes.
