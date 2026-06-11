# Research: sources/mold/third-party/xxhash/tests/collisions/allcodecs/dummy.c

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/tests/collisions/allcodecs/dummy.c`
Purpose: intentionally weak example hash used to validate collision-tester integration and produce obvious collisions. Important symbol: `badsum32()` sums bytes plus seed. Dependencies: `dummy.h`. Integration role: non-xxHash baseline in collision tests. Risks/study notes: trivial linear hash is not for production quality evaluation; good for sanity-checking the tester.
