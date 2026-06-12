# Research: sources/valgrind/none/tests/pth_cancel1.c

## Purpose
This test verifies asynchronous pthread cancellation, cleanup-handler execution order, and `pthread_join` returning `PTHREAD_CANCELED`.

## Important APIs/data structures
`thread_cleanup()` prints the cleanup argument. `thread_main()` pushes two cleanup handlers, enables asynchronous cancellation, enables cancellation, and blocks in `pause()`.

## Control flow
`main()` creates the worker, sleeps one second so it reaches `pause`, calls `pthread_cancel`, joins the thread, and prints whether the result pointer equals `PTHREAD_CANCELED`.

## Dependencies
The file depends on POSIX thread cancellation APIs, cleanup push/pop macros, Unix `pause`, and `sleep`.

## Integration points
It tests Valgrind's pthread cancellation emulation and stack cleanup behavior. Cleanup handler unwinding is visible through deterministic printed arguments.

## Risks
Asynchronous cancellation is inherently timing-sensitive, though the sleep reduces the race. Cleanup pop calls are not expected to execute because cancellation occurs before normal return.

## Test/build signals
Expected output shows both cleanup messages and `result is correct`, followed by exit `0`. Missing cleanup or an incorrect result indicates cancellation or join-state regression.
