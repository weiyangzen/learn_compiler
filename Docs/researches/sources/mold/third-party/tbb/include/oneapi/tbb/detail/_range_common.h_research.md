# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_range_common.h

Source group: `group-007402-b59e3bed9d39`
Grouped report: `Docs/researches/groups/group-007402-b59e3bed9d39_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_range_common.h`
- Purpose: shared range/splitting utilities and C++20 range/iterator concepts for TBB algorithms.
- Important symbols: `split`, `proportional_split`, `range_split_object_provider`, `get_range_split_object`, `range_iterator_type`, and concepts `blocked_range_value`, `splittable`, `tbb_range`, `container_based_sequence`.
- Dependencies/integration: relies on `_utils.h` concept helpers; intended for partitioners and algorithm templates that need uniform split semantics.
- Configuration: concept-heavy API only activates under `__TBB_CPP20_CONCEPTS_PRESENT`.
- Risks/study notes: `range_split_object_provider` chooses `proportional_split` only if the `Range` constructor exists; otherwise it silently degrades to `split`, so proportional partitioning support is opt-in by type shape.
