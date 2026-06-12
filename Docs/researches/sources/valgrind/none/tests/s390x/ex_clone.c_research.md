# Research: sources/valgrind/none/tests/s390x/ex_clone.c

## Purpose
`ex_clone.c` checks `EX` behavior when used concurrently in a pthread-created secondary thread and the main thread.

## Important APIs/Data Structures
The important function is `threadfunc`, which copies from global `source` into a local buffer via `EX` over an `mvc` template. `main` performs a similar copy into global `target`.

## Control Flow
`main` creates one thread, then both threads loop 5000 times executing `EX`-mediated MVC templates with different register choices and copy lengths. Each thread prints its final copied string.

## Dependencies
It depends on pthreads, standard C library headers, Linux/s390x inline assembly, and `pthread_create`/`pthread_join`.

## Integration Points
This standalone test targets Valgrind handling of execute-instruction state across cloned threads. It complements single-threaded `ex.c`.

## Risks
The test is sensitive to thread scheduling and fixed-register inline assembly clobbers. The buffers are independent, but incorrect instrumentation of `EX` target state could leak between threads.

## Test/Build Signals
Successful execution prints the local thread buffer and global target buffer filled with copied `a` characters. Build requires pthread linkage and s390x assembler support.
