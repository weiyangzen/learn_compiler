# Research: sources/valgrind/none/tests/solaris/coredump_many_threads.c

## Purpose
Creates a multi-threaded Solaris process that crashes from a non-main thread so Valgrind core dump support can be checked with many thread records.

## Important APIs/Data Structures
`pthread_barrier_t`, `pthread_create`, `pthread_barrier_wait`, `sleep`, and `strerror` are the key APIs. Eight worker thread functions plus the main thread synchronize through one barrier.

## Control Flow
`main` initializes a barrier for nine participants, starts eight threads, waits at the barrier, and then sleeps. `thread_func5` waits with the rest, sleeps briefly, then writes to address `0x1` to trigger SIGSEGV while other threads remain sleeping.

## Dependencies
Requires pthreads and Solaris core dump handling under Valgrind. The associated filters inspect the generated `vgcore.*` with `/usr/bin/mdb`.

## Integration Points
The test connects thread creation, signal delivery, and core image thread-state emission. Its post-processing scripts normalize mdb status and stack output for regression comparison.

## Risks
Timing is deliberate but brittle: the crashing thread must fault after all threads are live. Barrier initialization count mismatches or scheduler delays could cause hangs rather than a useful core.

## Test/Build Signals
The expected signal is a segmentation fault with a core containing all nine threads. Build must link pthreads; post-test output is filtered by the Solaris coredump thread filters.
