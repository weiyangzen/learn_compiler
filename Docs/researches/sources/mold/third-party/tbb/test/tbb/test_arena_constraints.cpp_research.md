# Research: sources/mold/third-party/tbb/test/tbb/test_arena_constraints.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_arena_constraints.cpp`
Purpose: validates `task_arena::constraints`, affinity/concurrency binding, nested arena restoration, copy propagation, setter APIs, custom concurrency behavior, and leak resistance. Important symbols are `generate_constraints_variety`, `test_constraints_affinity_and_concurrency`, `recursive_arena_binding`, and `constraints_threads_per_core`.
Dependencies/integration: built on `common/common_arena_constraints.h`, `tbb/parallel_for.h`, and hwloc-backed helpers; some tests are gated by `__TBB_HWLOC_VALID_ENVIRONMENT && __HWLOC_CPUBIND_PRESENT`, while leak tests are skipped under TSAN. Risks/study notes: many behaviors here are environment-sensitive and partly implementation-specific; the memory leak test is heuristic, using stabilized RSS over repeated arena construction rather than exact leak accounting.
