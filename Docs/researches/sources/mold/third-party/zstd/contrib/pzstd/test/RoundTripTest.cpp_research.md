# Research: sources/mold/third-party/zstd/contrib/pzstd/test/RoundTripTest.cpp

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/test/RoundTripTest.cpp`
- Purpose: long randomized standalone stress harness repeatedly generating files/options and demanding successful pzstd round trips.
- Important symbols/deps: `generateInputFile()`, `generateOptions()`, `roundTrip()`, progress logging, 10,000 outer iterations with 10 option variants each.
- Risks/study notes: this is not a gtest unit; it is a custom executable returning `1` on first failure. It is broad fuzz-style coverage for concurrency/parameter combinations rather than precise behavioral assertions.
