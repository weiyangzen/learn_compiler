# Research: sources/uclibc-ng/libpthread/linuxthreads/cancel.c

## Purpose
- Implements LinuxThreads cancellation state/type control, `pthread_cancel`, cancellation points, cleanup handler stack operations, and forced wrapper linkage for static builds.
- It coordinates cancellation with thread descriptors, wait-object extrication, restart signals, and cleanup unwinding.

## Important APIs/Data Structures
- Public/internal symbols observed: `libpthread_hidden_proto`, `libpthread_hidden_def`, `pthread_testcancel`, `_pthread_cleanup_push`, `_pthread_cleanup_pop`, `_pthread_cleanup_push_defer`, `strong_alias`, `pthread_setcancelstate`, `pthread_setcanceltype`, `__pthread_cleanup_push_defer`, `_pthread_cleanup_pop_restore`, `__pthread_cleanup_pop_restore`.
- Included headers: `<errno.h>`, `"pthread.h"`, `"internals.h"`, `"spinlock.h"`, `"restart.h"`, `<bits/stackinfo.h>`, `<stdio.h>`.
- Important structs mentioned: `_pthread_cleanup_buffer`.
- Important macros include: `FRAME_LEFT`.

## Control Flow
- State/type setters validate input, store old values when requested, update descriptor fields, and immediately exit if pending asynchronous cancellation becomes enabled.
- `pthread_cancel` locks the target handle, marks the thread canceled, invokes any registered extrication hook, then either restarts a suspended thread or sends the cancellation signal.
- Cleanup push/pop routines maintain the per-thread cleanup chain and preserve deferred cancellation state where required.

## Dependencies
- Depends on LinuxThreads public headers such as `pthread.h/semaphore.h and private runtime headers such as internals.h`, `spinlock.h`, queue, restart, or machine helpers where included.
- Depends on uClibc hidden-symbol and alias macros to share implementation between libc, libpthread, and static/shared builds.

## Integration Points
- Used by the `libpthread/linuxthreads/Makefile.in` source list to build the LinuxThreads implementation selected by `PTDIR`.
- Interacts with the thread descriptor model in `internals.h`, manager requests, cancellation state, and debugger-facing `linuxthreads_db` data where applicable.
- Must remain compatible with generated public headers installed into the build include directory.

## Risks
- Races among cancellation, wait queues, and descriptor lifetime can produce missed wakeups or invalid-handle access.
- Stack-growth-dependent cleanup filtering must match the target architecture.
- Asynchronous cancellation paths must not run cleanup handlers out of order.

## Test/Build Signals
- Build participation is controlled by the linuxthreads `Makefile.in` and the selected `PTDIR`; compile signals come from both static archive and shared-object object lists.
- Symbol alias and hidden-definition coverage should be checked by linking libpthread users against both static and shared variants.
- Useful behavioral tests are boundary-value tests around the public API plus cross-architecture compilation where the file is architecture-specific.
