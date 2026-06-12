# Research: sources/valgrind/none/tests/ppoll_alarm.c

## Purpose
This test targets Valgrind bug 359871, where a client could block Valgrind's internal kill signal through a syscall signal mask. It uses `ppoll` with a full signal set in a worker thread, then expects an unhandled `SIGALRM` to terminate the process.

## Important APIs/data structures
The main shared state is `ready`, guarded by `pthread_mutex_t mutex` and `pthread_cond_t cond`. The worker uses `sigset_t ss`, `sigfillset`, and `ppoll(NULL, 0, &ts, &ss)` with a long timeout.

## Control flow
`main()` creates `mythr`, waits until the worker signals readiness, arms `alarm(1)`, and then sleeps forever. `mythr()` announces readiness and loops in `ppoll` with all signals nominally masked.

## Dependencies
The file requires `_GNU_SOURCE` for `ppoll`, POSIX threads, POSIX signals, and Unix alarm/sleep behavior. It is Linux-oriented because `ppoll` and the Valgrind signal interaction are Linux-specific in practice.

## Integration points
The test integrates with Valgrind's none-tool signal/syscall wrapping paths. It exercises the syscall wrapper's handling of temporary masks supplied by `ppoll`.

## Risks
The test is intentionally killed by `SIGALRM`; harness configuration must treat that termination as expected. Scheduling issues are mitigated by the readiness condition variable, but signal behavior remains platform-sensitive.

## Test/build signals
The expected signal is process termination by `SIGALRM` after the worker enters `ppoll`. A hang suggests Valgrind allowed an internal or terminating signal to remain blocked.
