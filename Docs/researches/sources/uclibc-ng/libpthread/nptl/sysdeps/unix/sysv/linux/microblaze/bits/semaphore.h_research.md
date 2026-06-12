# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/microblaze/bits/semaphore.h

## Purpose
- Public semaphore ABI header for microblaze; it defines the opaque `sem_t` storage used by POSIX semaphore APIs.

## Important APIs/Data Structures
- Defines `SEM_FAILED`, `__SIZEOF_SEM_T` where applicable, and the `sem_t` union with character storage plus alignment member.

## Control Flow
- Header-only; runtime semaphore implementations treat the opaque storage as internal semaphore state.

## Dependencies
- Depends on architecture word size/alignment and on POSIX semaphore users including `sem_init`, `sem_wait`, and `sem_post`.

## Integration Points
- Used by `<semaphore.h>` consumers and by NPTL semaphore implementation files; it must agree with `struct new_sem`/`old_sem` expectations in internals.

## Risks
- Changing size or alignment is ABI-breaking; too-small storage corrupts futex-backed semaphore state.

## Test/Build Signals
- Build/test signals are semaphore header compilation, `sizeof(sem_t)` ABI checks, and sem_init/sem_wait/sem_post tests across process-private and pshared modes.
