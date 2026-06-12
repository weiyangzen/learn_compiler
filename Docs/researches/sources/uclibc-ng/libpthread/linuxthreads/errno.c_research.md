# Research: sources/uclibc-ng/libpthread/linuxthreads/errno.c

## Purpose
- Provides per-thread `errno` and related error-location accessors for LinuxThreads.
- It redirects libc error storage through the current thread descriptor when running in a threaded process.

## Important APIs/Data Structures
- Public/internal symbols observed: `__errno_location`, `__h_errno_location`.
- Included headers: `<errno.h>`, `<netdb.h>`, `"pthread.h"`, `"internals.h"`, `<stdio.h>`.

## Control Flow
- Accessor functions locate the current thread descriptor and return the address of per-thread error fields.
- Fallback behavior covers early startup or non-threaded cases where global libc storage may still be used.
- Hidden/alias symbols make libc and libpthread agree on the same error-location entry points.

## Dependencies
- Depends on LinuxThreads public headers such as `pthread.h/semaphore.h and private runtime headers such as internals.h`, `spinlock.h`, queue, restart, or machine helpers where included.
- Depends on uClibc hidden-symbol and alias macros to share implementation between libc, libpthread, and static/shared builds.

## Integration Points
- Used by the `libpthread/linuxthreads/Makefile.in` source list to build the LinuxThreads implementation selected by `PTDIR`.
- Interacts with the thread descriptor model in `internals.h`, manager requests, cancellation state, and debugger-facing `linuxthreads_db` data where applicable.
- Must remain compatible with generated public headers installed into the build include directory.

## Risks
- Incorrect early-startup fallback can break errno before the thread system is initialized.
- Per-thread pointers in the descriptor must be initialized before any wrapped syscall stores errors.
- ABI aliases are sensitive because libc, libpthread, and applications may all reference the symbols.

## Test/Build Signals
- Build participation is controlled by the linuxthreads `Makefile.in` and the selected `PTDIR`; compile signals come from both static archive and shared-object object lists.
- Useful behavioral tests are boundary-value tests around the public API plus cross-architecture compilation where the file is architecture-specific.
