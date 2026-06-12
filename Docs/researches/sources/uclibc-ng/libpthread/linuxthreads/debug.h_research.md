# Research: sources/uclibc-ng/libpthread/linuxthreads/debug.h

## Purpose
- Provides optional LinuxThreads debugging macros and hooks used when pthread debugging support is configured.
- It isolates debug/event instrumentation from the normal fast paths.

## Important APIs/Data Structures
- This file primarily exposes macros, declarations, or make-time behavior rather than normal function definitions.
- Included headers: `<features.h>`.
- Important macros include: `DEBUG_PT`, `PDEBUG`, `_PT_DEBUG_H`.

## Control Flow
- Preprocessor conditionals choose whether debug macros expand to event-reporting code or no-op behavior.
- Runtime code includes this header to notify thread-db/debugger integrations at thread lifecycle points.
- No standalone runtime control flow exists in the header.

## Dependencies
- Depends on LinuxThreads public headers such as `pthread.h/semaphore.h and private runtime headers such as internals.h`, `spinlock.h`, queue, restart, or machine helpers where included.
- Depends on uClibc hidden-symbol and alias macros to share implementation between libc, libpthread, and static/shared builds.

## Integration Points
- Used by the `libpthread/linuxthreads/Makefile.in` source list to build the LinuxThreads implementation selected by `PTDIR`.
- Interacts with the thread descriptor model in `internals.h`, manager requests, cancellation state, and debugger-facing `linuxthreads_db` data where applicable.
- Must remain compatible with generated public headers installed into the build include directory.

## Risks
- Debug macros must not change behavior when disabled.
- When enabled, event reporting must not introduce deadlocks around thread-manager locks.
- The header depends on debugger-facing structures staying compatible with `linuxthreads_db`.

## Test/Build Signals
- Build participation is controlled by the linuxthreads `Makefile.in` and the selected `PTDIR`; compile signals come from both static archive and shared-object object lists.
- Useful behavioral tests are boundary-value tests around the public API plus cross-architecture compilation where the file is architecture-specific.
