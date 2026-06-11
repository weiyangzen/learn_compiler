# Research: sources/mold/third-party/xxhash/tests/bench/benchfn.c

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/tests/bench/benchfn.c`
Purpose: generic timed benchmarking framework independent of hashing specifics. Important symbols: `BMK_benchFunction()` measures repeated runs over block arrays and optional init/error callbacks; `BMK_benchTimedFn()` adaptively increases `nbLoops` to target a run budget; `BMK_timedFnState_s` tracks cumulative budget and best run. Dependencies: `timefn.h` for timing and `benchfn.h` for public types. Integration role: shared utility below `benchHash.c`; could benchmark arbitrary block-processing functions. Risks/study notes: uses asserts heavily; loop scaling is heuristic; `BMK_extract_*` intentionally abort on misuse, so callers must branch on `BMK_isSuccessful_runOutcome()`.
