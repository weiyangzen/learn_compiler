# Research: sources/valgrind/none/tests/tls_so.c

## Purpose
Provides shared-object accessor functions for TLS variables local to the shared object and shared across executable/shared-object boundaries.

## Important APIs/Data Structures
`extern __thread int so_extern`, `static __thread int so_local`, `extern __thread int global`, and accessors `test_so_extern`, `test_so_local`, `test_so_global` are key.

## Control Flow
Each accessor returns the address of one TLS variable so `tls.c` worker threads can increment and compare per-thread state.

## Dependencies
Depends on `config.h`, TLS support, and shared-object linkage with `tls2_so.c` and the main executable.

## Integration Points
Integrates TLS storage in DSOs with main-program TLS references under Valgrind.

## Risks
Returning raw TLS addresses is correct for the current thread only; callers must not share pointers across threads. The test calls inside each thread, which is the intended pattern.

## Test/Build Signals
Build success as a shared object and clean `tls.c` comparisons are the signals.
