# Research: sources/valgrind/callgrind/tests/clreq.c

## Purpose
`clreq.c` is a Callgrind client-request regression test. It runs small deterministic work blocks while issuing Callgrind macros for zeroing counters, dumping counters, dumping with a label, toggling collection, stopping instrumentation, and starting instrumentation.

## Important APIs/Data Structures
- The file includes `../callgrind.h` for client-request macros and `RUNNING_ON_VALGRIND`.
- `some_work(int sum)` performs a simple loop that produces instruction and call activity.
- `some_callgrind_clreqs()` surrounds work with `CALLGRIND_ZERO_STATS`, `CALLGRIND_DUMP_STATS`, and `CALLGRIND_DUMP_STATS_AT("Please dump here")`.
- `more_callgrind_clreqs()` toggles collection off/on around repeated request sequences with `CALLGRIND_TOGGLE_COLLECT`.
- `main()` exercises stop/start instrumentation through `CALLGRIND_STOP_INSTRUMENTATION` and `CALLGRIND_START_INSTRUMENTATION`.

## Control Flow
The test begins with `main()` calling `more_callgrind_clreqs()` while instrumentation is in its initial state. It then stops instrumentation, repeats the same nested client-request sequence, starts instrumentation again, repeats, stops once more, repeats, and finally starts instrumentation before returning `RUNNING_ON_VALGRIND`. The nested request functions ensure dumps and zeroing occur both while collection is enabled and after collection has been toggled.

## Dependencies
This test depends on Callgrind's public client-request macros and Valgrind's `RUNNING_ON_VALGRIND` macro expansion. It depends on `main.c` handling request codes for dump, dump-at, zero, toggle collect, stop instrumentation, and start instrumentation. It does not require libc beyond ordinary C runtime support.

## Integration Points
- `clreq.vgtest` runs this binary under Callgrind.
- `clreq.stderr.exp` validates normalized messages and dump behavior.
- The test reaches `CLG_(handle_client_request)()` in `main.c` through `VALGRIND_DO_CLIENT_REQUEST` style macros from `callgrind.h`.
- Instrumentation toggling exercises translation discard and simulator/thread reset paths indirectly.

## Risks
The test intentionally mixes collection toggles with instrumentation toggles; regressions may only show up if request handling updates the correct state variable (`collect` versus global instrumentation). Dump labels are user-visible and can affect expected stderr output. If `some_work()` is optimized too aggressively by a compiler, it may reduce the amount of generated profile activity, although the main signal is request handling rather than exact counts.

## Test/Build Signals
The binary should compile as a plain C test with the relative Callgrind header include. Under Callgrind, it should return nonzero only when actually running on Valgrind, emit expected dump/zero/toggle messages after filtering, create the expected dump parts, and avoid assertion failures when requests are issued while instrumentation is stopped.
