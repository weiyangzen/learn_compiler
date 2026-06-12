# Research: sources/valgrind/helgrind/tests/hg04_race.c

## Purpose
This negative test creates a straightforward race on a global integer while preserving a deep call stack for error-report quality.

## Important APIs/Data Structures
Global `shared` is incremented in `th10()`. Wrapper functions `th1()` through `th9()` are marked `noinline` so stack traces retain multiple frames.

## Control Flow
`main()` starts one thread, sleeps to force a predictable first access, starts a second thread, and joins both. Each thread reaches `shared++` through the same nested function chain.

## Dependencies
It depends on pthreads, sleep, and GCC-style `__attribute__((noinline))`.

## Integration Points
This test checks race detection plus backtrace filtering and history-level expected outputs.

## Risks
Compiler behavior matters for preserving frames; removing `noinline` would reduce diagnostic coverage.

## Test/Build Signals
Expected stderr includes a race on `shared` with meaningful client stack frames from the `th*` chain.
