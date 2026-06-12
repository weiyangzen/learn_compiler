# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/m68k/pt-machine.h

## Purpose
Provides m68k stack and atomic synchronization primitives for LinuxThreads.

## Important APIs/Data Structures
Defines `testandset`, `CURRENT_STACK_FRAME`, `HAS_COMPARE_AND_SWAP`, and `__compare_and_swap`.

## Control Flow
Uses m68k assembly for atomic bit/word operations and stack pointer capture.

## Dependencies
Includes `<features.h>` and depends on m68k assembler constraints and memory model.

## Integration Points
Enables native CAS paths in `spinlock.h` and stack-based descriptor lookup in `pthread.c`.

## Risks
CAS semantics must align with LinuxThreads acquire expectations. Stack pointer extraction must work under compiler optimization.

## Test/Build Signals
Run m68k builds through mutex/rwlock/semaphore contention and `pthread_self` correctness tests.
