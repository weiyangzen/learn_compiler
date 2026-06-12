# Research: sources/uclibc-ng/libpthread/linuxthreads/semaphore.h

## Purpose
Defines the LinuxThreads semaphore ABI and function prototypes for POSIX semaphore operations.

## Important APIs/Data Structures
Defines `_pthread_descr` if needed and `sem_t` as a struct containing a `_pthread_fastlock`, integer value, and waiting-thread descriptor list. Also defines `SEM_FAILED` and `SEM_VALUE_MAX`.

## Control Flow
This header has no runtime control flow. It conditionally exposes `sem_timedwait` when XSI/POSIX 2001 interfaces are enabled.

## Dependencies
Includes `<features.h>`, `<sys/types.h>`, `<limits.h>`, `and conditionally <time.h> for struct timespec. It depends on _pthread_fastlock` being visible from pthread internals included by users of this private header layout.

## Integration Points
`semaphore.c` implements the declared APIs and manager request handling references `sem_t *` for `REQ_POST`.

## Risks
The public shape of `sem_t` is ABI-sensitive. Changing field order, type, or maximum value affects binary compatibility and synchronization semantics.

## Test/Build Signals
Compile semaphore users with and without `__USE_XOPEN2K`, verify `sizeof(sem_t)` compatibility, and run the semaphore behavior tests from `semaphore.c`.
