# Research: sources/valgrind/helgrind/tests/pth_destroy_cond.c

## Purpose
This regression verifies Helgrind detects and survives destruction of a condition variable while it is part of an active wait/signal protocol.

## Important APIs/Data Structures
Globals are `pthread_mutex_t mutex`, `pthread_cond_t cond`, `pthread_t thread`, and `int ready`. `ThreadFunction()` signals readiness and then wrongly destroys `cond` while still under the mutex.

## Control Flow
`main()` initializes synchronization objects, locks the mutex, starts the child, waits in a loop for `ready`, unlocks, joins, destroys the mutex, and prints `finished`. The child sets `ready`, signals, destroys the condvar, and unlocks.

## Dependencies
It depends on pthread condition variables and errno/stdio headers.

## Integration Points
It targets bug 295590 behavior and expected stderr for invalid condition-variable lifecycle handling.

## Risks
The destruction occurs after signaling but while the parent may still be returning from wait; small timing changes could alter diagnostics. The invalid operation is intentional.

## Test/Build Signals
Expected output includes `finished` and Helgrind diagnostics for condition-variable misuse without tool crash.
