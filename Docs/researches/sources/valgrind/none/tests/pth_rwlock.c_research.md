# Research: sources/valgrind/none/tests/pth_rwlock.c

## Purpose
This test checks bulk initialization and destruction of pthread read-write locks.

## Important APIs/data structures
`LOCKS` is 2000, and `pthread_rwlock_t locks[LOCKS]` is allocated on the stack. Each API error is formatted with `strerror`.

## Control flow
`main()` iterates from `0` to `LOCKS - 1`, initializing each lock. It then iterates again and destroys every lock. Any failure prints the index and exits `1`.

## Dependencies
The source uses `_XOPEN_SOURCE 600`, POSIX read-write locks, C library diagnostics, and stack storage large enough for the lock array.

## Integration points
It exercises Valgrind's pthread rwlock intercepts and object lifecycle tracking without concurrent contention.

## Risks
The array size makes the test sensitive to stack limits only on constrained environments. It does not test read/write lock acquisition, only init/destroy paths.

## Test/build signals
Success is silent exit `0`. A diagnostic naming `pthread_rwlock_init[n]` or `pthread_rwlock_destroy[n]` identifies the failing lifecycle point.
