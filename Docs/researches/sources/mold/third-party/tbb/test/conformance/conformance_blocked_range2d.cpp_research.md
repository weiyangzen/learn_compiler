# Research: sources/mold/third-party/tbb/test/conformance/conformance_blocked_range2d.cpp

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_blocked_range2d.cpp`
Equivalent conformance coverage for `blocked_range2d`. It uses tag-distinguished abstract row/column value types to ensure the API preserves type separation, then validates serial emptiness/divisibility/splitting semantics, parallel coverage over a 2-D byte array, proportional splitting, and deduction guides. Study note: split validation explicitly accounts for whichever dimension the implementation chooses to split.
