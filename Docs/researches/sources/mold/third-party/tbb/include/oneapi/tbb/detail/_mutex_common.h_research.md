# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_mutex_common.h

Source group: `group-007402-b59e3bed9d39`
Grouped report: `Docs/researches/groups/group-007402-b59e3bed9d39_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_mutex_common.h`
- Purpose: C++20 concepts describing the scoped-lock API shape expected from TBB mutex types.
- Important symbols: `mutex_scoped_lock`, `rw_mutex_scoped_lock`, `scoped_lockable`, `rw_scoped_lockable`.
- Dependencies/integration: depends on `_utils.h` concept helpers like `adaptive_same_as`; used as compile-time constraints for mutex-aware templates when concepts are enabled.
- Configuration: fully inactive unless `__TBB_CPP20_CONCEPTS_PRESENT` is set.
- Risks/study notes: this is interface validation only, not implementation. In non-strict mode `adaptive_same_as` allows convertibility instead of exact type equality, so constraints are intentionally loose.
