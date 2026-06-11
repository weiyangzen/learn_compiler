# Research: sources/mold/third-party/tbb/test/tbb/test_parallel_phase.cpp

Source group: `group-007420-3c4cd612cfbb`
Grouped report: `Docs/researches/groups/group-007420-3c4cd612cfbb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_parallel_phase.cpp`
- Purpose/coverage: preview-only performance/behavior test for `task_arena` parallel phases and leave policies, measuring worker start-latency under normal, `fast`, scoped, and one-shot phase configurations.
- Key symbols/integration/risk notes: `measure_median_start_time` and the `start_time_collection*` class family wrap `start_parallel_phase`, `end_parallel_phase(with_fast_leave)`, and `scoped_parallel_phase`; depends on `task_arena`, `this_task_arena::enqueue`, `SpinBarrier`, and median helpers. Risks are timing sensitivity and noisy `WARN_MESSAGE` expectations rather than hard correctness checks; study this as behavioral benchmarking of worker retention, not strict functional verification.
