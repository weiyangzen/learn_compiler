# Research: sources/mold/third-party/xxhash/tests/bench/bhDisplay.c

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/tests/bench/bhDisplay.c`
Purpose: CSV-ish presentation layer for benchmark results. Important symbols: `bench_largeInput()`, `bench_throughput_smallInputs()`, `bench_latency_smallInputs()`, and random-length variants; each loops over sizes and prints derived metrics. Dependencies: `benchHash.h` for measurement and `bhDisplay.h` for `Bench_Entry`. Integration role: drives benchmark sweeps once hash candidate tables are defined. Risks/study notes: output is streaming `printf` with `fflush(NULL)` after each cell; “large input” reports MB/s via `nbhps * inputSize / 1_000_000`, not MiB/s.
