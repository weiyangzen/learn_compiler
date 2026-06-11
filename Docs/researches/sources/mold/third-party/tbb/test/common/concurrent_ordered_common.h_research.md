# Research: sources/mold/third-party/tbb/test/common/concurrent_ordered_common.h

Source group: `group-007412-3d3897cb4fe1`
Grouped report: `Docs/researches/groups/group-007412-3d3897cb4fe1_research.md`

## `sources/mold/third-party/tbb/test/common/concurrent_ordered_common.h`
- Purpose: ordered-container extension layer atop `concurrent_associative_common.h`, adding ordering, bound-query, constructor-shape, heterogeneous-compare, and relational-comparison tests.
- Important symbols: `__TBB_TEST_CPP20_COMPARISONS`, `OrderChecker`, `check_container_order`, `test_ordered_methods`, `test_concurrent_order`, `OrderedMoveTraitsBase`, `TransparentLess`, `check_heterogeneous_bound_functions`, and comparison suites for two-way/three-way comparable element types.
- Dependencies/integration: includes `config.h`, `common/concurrent_associative_common.h`, and `test_comparisons.h`; used by concurrent ordered map/set tests to validate sorted iteration and comparator-aware APIs.
- Risks/study notes: multicontainers relax strict-order checking to “not greater” semantics for duplicates. Three-way comparison coverage is compiled only when both comparisons and concepts support macros are enabled.
