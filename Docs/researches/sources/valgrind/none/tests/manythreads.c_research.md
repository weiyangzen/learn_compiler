# Research: sources/valgrind/none/tests/manythreads.c

## Purpose
This test repeatedly creates and joins threads to catch thread lifetime leaks. The opening comment states the goal directly: make sure thread lifetime handling does not leak.

## Important APIs/data structures
The test uses `pthread_t`, `pthread_create()`, `pthread_join()`, and `printf()`. The thread entry `func()` immediately returns `NULL`.

## Control flow
`main()` loops 10,000 times. Every 1,000 iterations after zero it prints progress, creates a thread running `func()`, and joins it before continuing to the next iteration.

## Dependencies
The file depends on pthread support and a runtime that can create many sequential threads. There are no Valgrind-specific headers.

## Integration points
The integration point is Valgrind's thread creation, join, cleanup, and leak accounting. Since only one extra thread is alive at a time, any growth is likely due to lifecycle bookkeeping rather than concurrency load.

## Risks
System thread limits are less likely to matter because threads are joined immediately, but slow environments can make 10,000 iterations expensive. The test does not check return values from pthread calls.

## Test/build signals
Build requires linking with pthreads. Runtime success prints progress at 1000-iteration intervals and exits 0 without leak reports or thread-wrapper failures.
