# Research: sources/mold/third-party/tbb/test/tbb/test_partitioner.cpp

Source group: `group-007420-3c4cd612cfbb`
Grouped report: `Docs/researches/groups/group-007420-3c4cd612cfbb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_partitioner.cpp`
- Purpose/coverage: internal partitioner tests focused on static partitioner affinity retention across repeated runs and custom-range splitting behavior with and without `proportional_split`.
- Key symbols/integration/risk notes: `task_affinity_retention::leaving_observer`, `task_affinity_retention::test`, and `test_custom_range`; depends on `task_scheduler_observer`, `task_arena`, `parallel_for`, `global_control`, `SpinBarrier`, and `oneapi::tbb::mutex`. Risks are scheduler-timing sensitivity and debug-only warnings in affinity tests; the custom-range section is useful for understanding how `static_partitioner` interprets user-provided split constructors.
