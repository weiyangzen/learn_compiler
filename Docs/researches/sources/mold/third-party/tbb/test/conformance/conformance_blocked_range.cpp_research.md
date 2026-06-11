# Research: sources/mold/third-party/tbb/test/conformance/conformance_blocked_range.cpp

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_blocked_range.cpp`
Basic conformance tests for 1-D `blocked_range`. `SerialTest` exhaustively checks empty/divisible/size/split behavior with an abstract value type, `ParallelTest` uses `parallel_for` to strike a global byte array exactly once per covered element, and separate cases verify proportional splitting and C++17 deduction guides. Integration role is foundational range semantics validation; main risk is heavy reliance on global `Array` size and exhaustive loops for coverage.
