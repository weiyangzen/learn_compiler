# Research: sources/mold/third-party/tbb/test/common/test_comparisons.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/test_comparisons.h`
Comparison-conformance helpers for two-way and three-way comparable types. It offers generic test functions for equality/order results, synthetic types `TwoWayComparable`, `ThreeWayComparable`, `ThreeWayComparableOnly`, `LessComparableOnly`, plus post-check functions that verify which operators were actually invoked. Dependencies are `test.h` and optionally `<compare>` under `__TBB_TEST_CPP20_COMPARISONS`; main study note is that it tests both semantic correctness and operator-selection strategy.
