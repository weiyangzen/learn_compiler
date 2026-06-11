# Research: sources/mold/third-party/tbb/test/conformance/conformance_arena_constraints.cpp

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_arena_constraints.cpp`
Conformance coverage for `task_arena::constraints` and topology discovery. Under `__TBB_HWLOC_VALID_ENVIRONMENT` it checks NUMA-aware arenas execute tasks, validates `info::numa_nodes()` against `system_info`, and optionally verifies hybrid core-type traversal; without HWLOC it asserts the fallback single-node `-1` contract and default concurrency. Dependencies come from `common_arena_constraints.h` and TBB info/task_arena APIs; risk is environment sensitivity, especially hardware topology availability.
