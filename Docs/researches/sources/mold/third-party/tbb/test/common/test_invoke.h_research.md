# Research: sources/mold/third-party/tbb/test/common/test_invoke.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/test_invoke.h`
Helpers for verifying TBB components use `std::invoke`-compatible call patterns. `SmartRange` wraps `blocked_range` and exposes `increase`, `reduction`, and `scan`; `SmartID` provides member functions for port/gateway submission and an observable `operate()` hook; `SmartValue` is a small arithmetic wrapper. The visible design is intentionally member-function heavy so tests can pass pointers-to-members into TBB algorithms/nodes.
