# Research: sources/mold/third-party/xxhash/tests/bench/bhDisplay.h

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/tests/bench/bhDisplay.h`
Purpose: declaration header for benchmark display helpers. Important symbols: `Bench_Entry { name, hash }` and the five exported sweep functions. Dependencies/integration: depends on `benchfn.h` for function signatures and is consumed by `main.c` and `hashes.h`. Risks/study notes: no formatting abstraction beyond stdout; hash wrappers must match `BMK_benchFn_t`.
