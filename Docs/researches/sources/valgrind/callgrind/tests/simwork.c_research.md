# Research: sources/valgrind/callgrind/tests/simwork.c

## Purpose
`simwork.c` is a deterministic workload for Callgrind cache and call-graph simulation tests. It allocates three large arrays, performs repeated reads and writes through a small call tree, dumps Callgrind statistics, and prints a simple numeric result.

## Important APIs/Data Structures
- `SIZE` is `100000`, producing arrays large enough to exercise data-cache behavior.
- Global pointers `a`, `b`, and `c` hold heap-allocated `double` arrays.
- `init()` initializes `a` and `b`.
- `do_add()` repeatedly updates `a` and writes `c`, producing both data reads and writes.
- `do_sum()` calls `do_add()` and then reads `c` to accumulate a sum.
- `do_some_work(int iter)` recursively calls itself once, calls `do_add()`, and then calls `do_sum()`.
- `main()` allocates arrays, issues `CALLGRIND_ZERO_STATS`, runs the workload, issues `CALLGRIND_DUMP_STATS`, prints `Sum: ...`, and returns `RUNNING_ON_VALGRIND`.

## Control Flow
The program allocates `a`, `b`, and `c`, zeroes Callgrind stats before initialization, initializes input arrays, then executes `do_some_work(1)`. The recursive call structure creates a predictable call graph: one nested `do_some_work(0)` path plus additional `do_add()` and `do_sum()` calls. After dumping Callgrind stats, it prints the rounded sum so stdout expected files can confirm the workload executed.

## Dependencies
The test depends on `../callgrind.h` for client-request macros, and on standard `stdio.h` and `stdlib.h` for output and allocation. It depends on Callgrind's cache/event instrumentation in `main.c` and `sim.c` for meaningful cache and instruction counters. It assumes allocation succeeds; no null checks are present.

## Integration Points
- Multiple `simwork*.vgtest` cases use this one binary with different Callgrind options.
- Expected stdout files validate the printed sum.
- Expected stderr files validate normalized cache, branch, write-back, hardware-prefetch, or combined simulator summaries.
- The recursive call shape integrates with Callgrind's call-stack and BBCC accounting as well as per-instruction cache costs.

## Risks
Compiler optimization can change loop shape, call inlining, and resulting profile structure, so the Valgrind test harness's compile flags matter. The arrays are intentionally large enough for cache effects, making exact counts host/config dependent and requiring filtered stderr. Missing allocation checks are acceptable for a regression workload but would produce crashes instead of clean test failures on severe memory pressure.

## Test/Build Signals
The binary should compile and link as a plain C test. Under Callgrind, it should print the expected `Sum:` line, produce profile dumps after `CALLGRIND_DUMP_STATS`, and exercise instruction refs, data reads/writes, D/I/LL misses, and optional branch/cache modes without simulator panics. The corresponding `simwork` expected files are the main validation signals.
