# Research: sources/mold/third-party/xxhash/tests/bench/benchHash.h

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/tests/bench/benchHash.h`
Purpose: public header for the benchmark engine. Important symbols: `BMK_benchMode` (`BMK_throughput`, `BMK_latency`), `BMK_sizeMode` (`BMK_fixedSize`, `BMK_randomSize`), and `bench_hash()`. Dependencies/integration: depends on `benchfn.h` for generic benchmark function signature; included by display code. Risks/study notes: API returns hashes/second, not bytes/second, so callers must convert when printing bandwidth.
