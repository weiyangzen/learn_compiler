# Research: sources/valgrind/none/tests/pth_exit2.c

## Purpose
This minimal test validates that a single-threaded program can call `pthread_exit(0)` from `main()` and terminate cleanly.

## Important APIs/data structures
The only API under test is `pthread_exit`. There are no global structures or worker threads.

## Control flow
`main()` immediately calls `pthread_exit(0)`. It does not return through normal C `return`.

## Dependencies
The file depends on pthread linkage and POSIX thread library startup/teardown.

## Integration points
It probes Valgrind's handling of initial-thread termination through pthread APIs in the absence of other threads.

## Risks
Because the test is extremely small, most failure information appears in Valgrind diagnostics or abnormal process status rather than program output.

## Test/build signals
Expected behavior is clean exit status `0`. Any hang, abnormal termination, or library-cleanup warning is a regression signal.
