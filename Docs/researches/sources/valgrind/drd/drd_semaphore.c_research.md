# Research: sources/valgrind/drd/drd_semaphore.c

## Purpose
`drd_semaphore.c` models POSIX/Solaris semaphore state and creates happens-before edges from successful `sem_post` calls to later successful waits.

## Important APIs/Data Structures
The file stores state in `struct semaphore_info` embedded in `DrdClientobj`. Important fields are `waits_to_skip`, logical `value`, `waiters`, `last_sem_post_tid`, and `last_sem_post_seg`, an expandable array of retained `Segment*` values. Public APIs include trace control, init/destroy/open/close, pre/post wait, pre/post post, and segment-creation statistics.

## Control Flow
Initialization creates or reuses a semaphore object, clears retained post segments, and initializes `waits_to_skip` to the starting value so initial tokens do not imply a post-derived happens-before edge. `semaphore_pre_wait` increments waiters; `semaphore_post_wait` decrements waiters/value, validates state, skips initial tokens if needed, otherwise pops a posted segment and combines it into the waiting thread when the poster was different. `semaphore_pre_post` increments value, retains the current thread's latest segment, pushes it onto the queue, and starts a new segment.

## Dependencies
The module depends on `drd_clientobj`, `drd_thread`, `drd_segment`, `drd_error`, `drd_suppression`, Valgrind expandable arrays, and Valgrind allocation/error/thread helpers.

## Integration Points
Semaphore intercepts in `drd_pthread_intercepts.c` call this module through DRD client requests. Segment references created here interact with the global segment list and thread conflict-set updates.

## Risks
The implementation comments note that failed `sem_post()` cannot be rolled back correctly without adding portable extra locking in the intercept layer. The segment queue helpers name push/pop as a queue but pop from the tail, so ordering depends on how `last_sem_post_seg` is semantically intended. Destroying a semaphore with waiters reports an error but client behavior is already undefined.

## Test/Build Signals
Tests should cover initial values, post/wait across different threads, wait by same thread as poster, try/timed wait failure, destroy while waited upon, and sem_open/sem_close. Build signals include `ClientSemaphore` layout assumptions and Valgrind `XA` APIs.
