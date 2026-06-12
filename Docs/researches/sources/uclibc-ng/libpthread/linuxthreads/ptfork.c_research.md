# Research: sources/uclibc-ng/libpthread/linuxthreads/ptfork.c

## Purpose
Implements `pthread_atfork` registration and pthread-aware `fork`/`vfork` handling for MMU builds, with a no-op `pthread_atfork` for NOMMU builds.

## Important APIs/Data Structures
Uses `struct handler_list`, `struct handler_list_block`, `pthread_atfork_lock`, `and three handler lists for prepare`, `parent`, `and child callbacks. Wraps __libc_fork in a local __fork aliased to fork and vfork`.

## Control Flow
Registration allocates one block and links prepare handlers LIFO while parent/child handlers are FIFO. `__fork` locks atfork state, calls prepare handlers, locks malloc and `pthread_once` internals, forks, then either resets locks/thread state in the child or unlocks in the parent before running the proper handler list.

## Dependencies
Depends on pthread mutexes, `internals.h`, `libc fork`, `malloc lock symbols selected by allocator configuration`, `__pthread_reset_main_thread`, `__fresetlockfiles`, `and __pthread_once_fork_*`.

## Integration Points
Connects threading to libc allocator locks, stdio lock reset, and once-control recovery. This file is the bridge that prevents child-process deadlocks caused by inherited locked state.

## Risks
Fork ordering is critical. Missing a lock reset can deadlock the child; running handlers in the wrong order violates POSIX expectations. Aliasing `vfork` to this wrapper is semantically sensitive.

## Test/Build Signals
Test handler ordering, fork while malloc/stdio/once are active, child thread identity reset, and NOMMU builds where `pthread_atfork` returns success without real fork support.
