# Research: sources/mold/third-party/tbb/test/common/common_arena_constraints.h

Source group: `group-007411-c2a27e2c76eb`
Grouped report: `Docs/researches/groups/group-007411-c2a27e2c76eb_research.md`

## `sources/mold/third-party/tbb/test/common/common_arena_constraints.h`
Purpose: hwloc-backed reference model for testing `task_arena::constraints` behavior, including NUMA, core types, and per-core thread limits. Important symbols: `get_processors_group_count`, `system_info`, `index_info`, `core_info`, `prepare_reference_affinity_mask`, `test_constraints_affinity_and_concurrency`, `get_arena_affinity`, and `generate_constraints_variety`. Dependencies: TBB task arena/info APIs, hwloc, Windows affinity APIs on supported builds, `concurrent_unordered_set`, and common test utilities. Integration role: computes a reference topology/affinity model and compares observed arena affinity and `default_concurrency()` against it. Risks/study notes: initialization order matters because `system_info::initialize()` must run before access; bitmap lifetime is manually managed and complex; behavior is heavily platform-conditional, especially around Windows processor groups and hybrid-CPU support.
