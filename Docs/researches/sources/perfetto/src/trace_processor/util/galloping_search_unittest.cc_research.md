# Research: sources/perfetto/src/trace_processor/util/galloping_search_unittest.cc

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/galloping_search_unittest.cc`
Purpose: validates galloping search against `std::lower_bound` across empty, singleton, dense, sparse, random-sorted, out-of-range, and duplicate-data scenarios. Important helpers are `ExpectedLowerBounds`, `GenerateUniformKeys`, and `GenerateSortedRandomKeys`. Integration role: confirms equivalence to standard lower-bound semantics under the sorted-key contract. Study note: tests do not cover unsorted keys, so misuse remains a silent-risk area.
