# Research: sources/mold/third-party/tbb/test/common/utils.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/utils.h`
Core shared utility layer for the TBB tests. It includes thread-range constants, `NativeParallelFor`, `median`, `FastRandom`, iterator category detection traits, zero-fill, lifetime/move helpers (`NoAfterlife`, `NoAssign`, `NoCopy`, `Movable`, `MoveOnly`, `LifeTrackableObject`), generic comparators, blocked-range helpers, and small math/sleep utilities. This file integrates nearly everywhere; risks are broad scope, many inline/header-defined entities, and test-focused semantics that are intentionally stricter than production-library utilities.
