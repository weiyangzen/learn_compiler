# Research: sources/valgrind/memcheck/tests/reach_thread_register.c

## Purpose

`reach_thread_register.c` reproduces a false-positive leak scenario where the only live pointer to an allocation is held in a helper thread register while another thread exits.

## Important APIs and Data Structures

The file uses global `pthread_mutex_t mu`, global `int cont`, a `pthread_barrier_t`, and a helper thread function that stores a malloc result in a `register int *i`. On x86/amd64 it uses inline assembly with the `S` constraint to keep `i` in a register.

## Control Flow

`main` initializes a barrier, creates the helper thread, waits for it to allocate and reach the barrier, destroys the barrier, prints that it is abandoning the helper, detaches the thread, and returns. The helper loops while `cont` remains true, repeatedly unlocking, yielding, and relocking.

## Dependencies

It depends on pthreads, scheduler/yield support, `stdio`, `stdlib`, `unistd`, and `config.h` architecture macros.

## Integration Points

The integration point is Memcheck's leak reachability scan over live thread registers during process exit. The test checks that register-held pointers in another live thread are considered reachable.

## Risks

Register allocation is compiler- and architecture-sensitive, and the file admits non-x86 targets may not keep `i` in a register. Thread timing also matters; the barrier is necessary to avoid exiting before the helper has allocated.

## Test and Build Signals

Expected stderr includes `Abandoning the helper.` without a false definite leak for the helper allocation. On some targets, weaker register placement may reduce coverage rather than indicate a Memcheck failure.
