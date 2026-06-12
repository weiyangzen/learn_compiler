# Research: sources/uclibc-ng/libpthread/linuxthreads/events.c

## Purpose
- Implements LinuxThreads debugger event reporting and event-mask control for thread lifecycle notifications.
- It bridges internal thread descriptors with `libthread_db` expectations.

## Important APIs/Data Structures
- Public/internal symbols observed: `__linuxthreads_create_event`, `__linuxthreads_death_event`, `__linuxthreads_reap_event`.
- Included headers: `"internals.h"`.

## Control Flow
- Event helpers inspect per-thread or global reporting flags, fill event buffers, and notify the manager/debugger path when a tracked event occurs.
- Control functions set, clear, or query event masks used by debugger integrations.
- The code is mostly inactive unless debug support or event reporting has been enabled.

## Dependencies
- Depends on LinuxThreads public headers such as `pthread.h/semaphore.h and private runtime headers such as internals.h`, `spinlock.h`, queue, restart, or machine helpers where included.
- Depends on uClibc hidden-symbol and alias macros to share implementation between libc, libpthread, and static/shared builds.

## Integration Points
- Used by the `libpthread/linuxthreads/Makefile.in` source list to build the LinuxThreads implementation selected by `PTDIR`.
- Interacts with the thread descriptor model in `internals.h`, manager requests, cancellation state, and debugger-facing `linuxthreads_db` data where applicable.
- Must remain compatible with generated public headers installed into the build include directory.

## Risks
- Event data must match the layout expected by `linuxthreads_db` or debugging tools will misidentify threads.
- Instrumentation must not perturb scheduling or locks in normal pthread execution.
- Conditional compilation can leave event paths untested in release builds.

## Test/Build Signals
- Build participation is controlled by the linuxthreads `Makefile.in` and the selected `PTDIR`; compile signals come from both static archive and shared-object object lists.
- Useful behavioral tests are boundary-value tests around the public API plus cross-architecture compilation where the file is architecture-specific.
