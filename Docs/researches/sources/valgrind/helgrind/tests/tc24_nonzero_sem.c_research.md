# Research: sources/valgrind/helgrind/tests/tc24_nonzero_sem.c

## Purpose
This positive semaphore test verifies Helgrind does not complain when a semaphore initialized with a nonzero count is used correctly by multiple waiters.

## Important APIs/Data Structures
`N_THREADS` is 3. A platform-abstracted `my_sem_init()` creates a semaphore with initial count three, and each child calls `my_sem_wait()`.

## Control Flow
`main()` initializes the semaphore, starts three child threads, joins all of them, then destroys the semaphore with platform-specific assertions.

## Dependencies
It depends on pthreads, semaphores, malloc/free for unnamed semaphore storage, Darwin named semaphore support, and OS macros.

## Integration Points
It complements semaphore misuse tests by serving as a valid nonzero-initial-count baseline.

## Risks
Darwin semaphore destruction behavior is special-cased. The helper allocates semaphore memory but does not free it after destroy, which is acceptable for the short regression process but not reusable library code.

## Test/Build Signals
Expected Helgrind output is clean for the semaphore waits and joins.
