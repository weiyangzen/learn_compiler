# Research: sources/valgrind/helgrind/tests/tc17_sembar.c

## Purpose
This test builds a barrier out of semaphores and mutexes, derived from libgomp, to verify Helgrind can infer barrier-like happens-before relationships from semaphore operations.

## Important APIs/Data Structures
`gomp_barrier_t` contains two mutexes, semaphores `sem1`, `sem2`, extra semaphore `xxx`, and counters `total` and `arrived`. Helper functions abstract semaphore initialization for Linux/Solaris/FreeBSD versus Darwin named semaphores.

## Control Flow
`main()` initializes a four-thread barrier and starts four children. Each child waits at the barrier, selected threads write `unprotected`, waits again, and exits after a final barrier. `gomp_barrier_wait()` uses mutexes and semaphores to fan in and release participants.

## Dependencies
It depends on pthreads, POSIX semaphores, malloc/free, sleep, and OS macros for Darwin semaphore handling.

## Integration Points
The test exercises Helgrind's semaphore intercepts and transitive happens-before graph construction. It also documents a historical false race around `bar->arrived`.

## Risks
The barrier implementation deliberately protects `arrived` with different mutexes in different phases, which can confuse lockset-style reasoning. Semaphore behavior differs on Darwin, requiring named semaphore handling.

## Test/Build Signals
Expected stderr should not report a race on `unprotected`; final stderr prints the result as 88.
