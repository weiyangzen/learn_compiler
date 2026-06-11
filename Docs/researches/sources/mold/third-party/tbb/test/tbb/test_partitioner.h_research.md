# Research: sources/mold/third-party/tbb/test/tbb/test_partitioner.h

Source group: `group-007421-43c059b4f124`
Grouped report: `Docs/researches/groups/group-007421-43c059b4f124_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_partitioner.h`
- Purpose: shared test utilities for TBB partitioner/range tests. It builds synthetic range types with controllable split behavior, collects split statistics, and models split trees/partitioner interaction edge cases.
- Important symbols:
  - `RangeStatisticData` and `RangeStatisticCollector`: track number of ranges created during proportional splitting and capture min/max range sizes once non-proportional balancing starts.
  - `RangeBase<DerivedRange, T>`: CRTP base implementing `begin/end/size/is_divisible/empty` and both `split` constructors; proportional split behavior is customizable via `compute_right_part` and `round`.
  - `TestRanges::*`: specialized fake ranges for rounding up/down, forced proportions (`Range1_2`, `Range1_999`, `Range999_1`), inverted proportions, exact integer splitting, and direct `tbb::blocked_range` coverage.
  - `BinaryTree`/`TreeNode`: reconstruct and compare split interval trees; useful for validating partitioner-generated decomposition.
  - `SimpleBody`, `SimpleReduceBody`: minimal bodies for algorithm tests.
  - `interaction_with_range_and_partitioner::*`: ranges asserting whether proportional vs non-proportional split constructors are used.
- Dependencies/configuration:
  - Uses `common/test.h` for `CHECK_MESSAGE`, `common/utils_report.h` for `REPORT`.
  - Uses `tbb::blocked_range`, `tbb::split`, `tbb::proportional_split`.
  - Heavily relies on range-concept constructor semantics from TBB algorithms.
- Integration role: this header is infrastructure for multiple partitioner/parallel algorithm tests, not a standalone test translation unit.
- Risks:
  - `RangeStatisticCollector` explicitly does not provide exclusive access; data collection is not thread-safe if shared concurrently.
  - `BinaryTree` owns raw pointers and assumes pushed nodes form a proper interval hierarchy.
  - Several checks depend on subtle split-constructor call ordering; implementation changes in TBB partitioners can break expectations without functional regressions.
- Study notes:
  - `m_provide_feedback` is stored in `RangeBase` but unused in this file; downstream tests likely inspect it via derived ranges.
  - `ExactSplitRange` is the most precise model for studying proportional rounding behavior.
  - `SplitConstructorAssertedRange` is a targeted probe for constructor dispatch, not a normal usable range.
