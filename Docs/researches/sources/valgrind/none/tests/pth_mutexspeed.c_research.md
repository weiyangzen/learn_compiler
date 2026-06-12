# Research: sources/valgrind/none/tests/pth_mutexspeed.c

## Purpose
This test repeatedly locks and unlocks a pthread mutex to provide a simple correctness and performance signal for uncontended mutex operations under Valgrind.

## Important APIs/data structures
`pthread_mutex_t mx` is initialized with `PTHREAD_MUTEX_INITIALIZER`. The loop count is `n = 100000`, and `r` accumulates lock/unlock return codes.

## Control flow
`main()` prints a begin message, runs 100,000 `pthread_mutex_lock`/`pthread_mutex_unlock` pairs, asserts both calls succeeded, prints a done message, and exits.

## Dependencies
It depends on POSIX mutex APIs, `assert`, and standard I/O.

## Integration points
The test stresses Valgrind's pthread mutex intercepts and scheduler bookkeeping in a deterministic single-threaded case.

## Risks
It is not a benchmark with stable timing assertions; the name signals speed pressure, but the test only asserts correctness. Assertion failures abort the process.

## Test/build signals
Expected output is the begin and done messages with the same count. Assertion failure or nonzero exit indicates broken uncontended mutex handling.
