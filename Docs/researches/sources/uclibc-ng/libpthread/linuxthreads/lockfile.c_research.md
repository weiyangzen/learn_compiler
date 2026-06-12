# Research: sources/uclibc-ng/libpthread/linuxthreads/lockfile.c

## Purpose
Documents the libpthread-side relationship to stdio stream locking. The actual `flockfile`, `funlockfile`, `and ftrylockfile` implementations live in libc for uClibc.

## Important APIs/Data Structures
Declares hidden pthread mutex attribute functions and `__fresetlockfiles`. There are no function bodies in this file.

## Control Flow
No runtime control flow is implemented here. The declarations allow other pthread fork/reset code to reference libc's lock reset helper and mutex attribute helpers.

## Dependencies
Includes `<stdio.h> and <pthread.h>. Depends on hidden aliases for __pthread_mutexattr_init`, `__pthread_mutexattr_settype`, `and __pthread_mutexattr_destroy`.

## Integration Points
`ptfork.c` calls `__fresetlockfiles` in the child after fork so inherited stdio locks are reset. `pthread.c` also directly adjusts `_stdio_user_locking` and `_stdio_openlist` during initialization.

## Risks
Because this file intentionally lacks implementations, link behavior depends on libc providing the referenced stdio lock reset symbol. Moving stream lock functions back into libpthread would need careful ABI and duplicate-symbol handling.

## Test/Build Signals
Build should verify no missing `__fresetlockfiles` reference. Runtime fork tests should hold stdio locks before `fork()` and ensure the child can use stdio without deadlock.
