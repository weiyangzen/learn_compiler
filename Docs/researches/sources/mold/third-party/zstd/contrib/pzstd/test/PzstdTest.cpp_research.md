# Research: sources/mold/third-party/zstd/contrib/pzstd/test/PzstdTest.cpp

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/test/PzstdTest.cpp`
- Purpose: round-trip tests for real pzstd compression/decompression across random small, large, huge, and highly compressible inputs.
- Important symbols/deps: uses `RDG_genBuffer`, `roundTrip()`, temp files, and randomized seeds; covers thread counts and compression levels.
- Risks/study notes: uses `std::tmpnam`, which is insecure/racy by modern standards but common in old tests. The extremely large test is disabled except for manual stress use.
