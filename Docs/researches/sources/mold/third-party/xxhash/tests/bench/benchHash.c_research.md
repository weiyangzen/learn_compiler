# Research: sources/mold/third-party/xxhash/tests/bench/benchHash.c

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/tests/bench/benchHash.c`
Purpose: core benchmarking engine for hash-throughput and latency measurement. Important symbols: `bench_hash_internal()` allocates deterministic input, builds `BMK_benchParams_t`, and repeatedly invokes timed runs; `benchLatency()` perturbs start offsets to approximate cache/misalignment-sensitive latency; `bench_hash()` selects throughput vs latency and fixed vs random-size modes. Dependencies: `benchHash.h` plus `benchfn` timed-run APIs. Integration role: reusable measurement layer used by CSV display routines. Risks/study notes: asserts require `size > 0`; return value is hashes/sec derived from best measured run, so interpretation differs between throughput and latency modes.
