# Research: sources/mold/third-party/xxhash/tests/collisions/sort.cc

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/tests/collisions/sort.cc`
Purpose: sorting helpers for collision candidates. Important symbols: `sort64()` using `std::sort`; `sort128()` currently uses `qsort(..., XXH128_cmp)` instead of the disabled C++ comparator path. Dependencies: `<algorithm>`, `xxhash.h`, `sort.hh`. Integration role: performance-critical step before duplicate counting in collision analysis. Risks/study notes: 128-bit path intentionally falls back to `qsort`, so 64-bit and 128-bit sort behavior/performance differ.
