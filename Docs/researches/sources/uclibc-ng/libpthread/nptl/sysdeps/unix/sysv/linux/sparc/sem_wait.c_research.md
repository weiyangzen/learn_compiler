# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/sparc/sem_wait.c

## Purpose
Implements POSIX semaphore operation `sem_wait.c` for Linux NPTL using atomic counters and futex waits/wakes.

## Important APIs/Data Structures
Exposes/implements `__sem_wait_cleanup`, `sem_wait`. Important data structure is `struct new_sem` with value, waiter count, and private/shared futex mode.

## Control Flow
The wait path tries a fast decrement, increments waiter accounting, enables asynchronous cancellation around futex waits, retries on races, and uses cleanup to repair waiter count if canceled.

## Dependencies
Includes `<errno.h>`, `<sysdep.h>`, `<lowlevellock.h>`, `<internaltypes.h>`, `<semaphore.h>`, `<pthreadP.h>`. Depends on `lowlevellock`/futex primitives and architecture atomic operations.

## Integration Points
Backs exported POSIX semaphore APIs and shares `struct new_sem` layout with architecture `bits/semaphore.h` and `internaltypes.h`.

## Risks
Semaphore correctness depends on atomic value/waiter ordering and cleanup on cancellation. Timed waits risk clock conversion bugs, timeout races, and incorrect futex private/shared selection.

## Test/Build Signals
Runtime signals should come from NPTL tests covering contention, cancellation, process-shared futexes, timed waits, robust/PI paths where applicable, and architecture assembly compilation.
