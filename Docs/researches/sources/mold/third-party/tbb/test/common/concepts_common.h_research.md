# Research: sources/mold/third-party/tbb/test/common/concepts_common.h

Source group: `group-007412-3d3897cb4fe1`
Grouped report: `Docs/researches/groups/group-007412-3d3897cb4fe1_research.md`

## `sources/mold/third-party/tbb/test/common/concepts_common.h`
- Purpose: C++20-only negative/positive test fixture library for TBB concept-constrained APIs. It synthesizes types that intentionally satisfy or violate required signatures, constness, copyability, destructibility, and return types.
- Important symbols: `State` drives overload selection; namespaces like `blocked_range_value`, `range`, `parallel_for_body`, `parallel_reduce_*`, `parallel_scan_*`, `hash_compare`, `rw_mutex`, and flow-graph body helpers expose `Correct`, `No...`, `Wrong...`, `Non...` aliases for test parametrization. `container_range` is the only explicit concept here, checking a TBB range plus iterator/value/grainsize shape.
- Dependencies/integration: pulls many TBB headers (`parallel_pipeline`, `parallel_for_each`, `flow_graph`, `parallel_scan`) plus local `iterator.h`; this is shared test infrastructure for compile-time concept coverage across algorithms, containers, and flow graph nodes.
- Risks/study notes: behavior is gated by `__TBB_CPP20_CONCEPTS_PRESENT`; most logic exists only through `requires`-controlled overload presence, so failures will appear as substitution/concept diagnostics rather than runtime assertions. The `RWMutex` section is especially dense because it models nested `scoped_lock` protocol and trait-constant edge cases.
