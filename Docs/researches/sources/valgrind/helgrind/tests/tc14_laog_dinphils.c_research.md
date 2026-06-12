# Research: sources/valgrind/helgrind/tests/tc14_laog_dinphils.c

## Purpose
This test uses the naive dining philosophers pattern to create inconsistent lock acquisition ordering across a ring of five locks.

## Important APIs/Data Structures
`phil[5]` stores thread ids. `chop[5]` stores padded mutexes, one per chopstick, with padding to separate mutex addresses.

## Control Flow
`main()` initializes five mutexes, starts five philosophers, sleeps briefly, and joins them. Each `dine()` loop repeatedly locks its left chopstick then right chopstick, then unlocks both.

## Dependencies
It depends on pthreads, sleep, stdlib, and assertions.

## Integration Points
It exercises Helgrind LAOG detection on a realistic cyclic locking pattern rather than a two-lock toy example.

## Risks
The naive algorithm can actually deadlock; the loop count and scheduling must avoid hanging in routine test runs. Padding assumes `pthread_mutex_t` is no larger than 120 bytes.

## Test/Build Signals
Expected stderr reports lock-order problems associated with the philosopher cycle.
