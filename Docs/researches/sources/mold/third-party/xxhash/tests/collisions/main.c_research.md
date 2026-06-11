# Research: sources/mold/third-party/xxhash/tests/collisions/main.c

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/tests/collisions/main.c`
Purpose: main implementation of the large-scale collision analysis tool. Important symbols/configuration: sample generators (`sampleFactory`) in sparse or `SLAB5` modes; optional Bloom-like filter (`Filter_insert`, `Filter_check`, `Filter_reduce`) to reduce memory; `search_collisions()` for generation/filter/store/sort/count pipeline; multithread dispatch via `POOL`; helper math for expected collision counts and partial high-bit analysis. Dependencies: `hashes.h`, `sort.hh`, `pool.h`, standard timing/resource APIs. Integration role: evaluates statistical collision behavior of xxHash variants and comparison hashes under heavy randomized sampling. Risks/study notes: extremely memory-hungry by design; many correctness checks are assert-based; filter mode trades speed for lower memory and changes workflow; 128-bit handling still sorts full hashes but much of filtering paths project through `h.h64`.
