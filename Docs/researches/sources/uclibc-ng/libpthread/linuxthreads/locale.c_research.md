# Research: sources/uclibc-ng/libpthread/linuxthreads/locale.c

## Purpose
Implements per-thread current-locale accessors for LinuxThreads when uClibc xlocale support is enabled.

## Important APIs/Data Structures
Defines `__curlocale` and `__curlocale_set`. Both operate on the `locale` member of the current `pthread_descr` via `THREAD_GETMEM` and `THREAD_SETMEM`.

## Control Flow
`__curlocale` obtains `thread_self()`, reads the descriptor locale, asserts it is non-null in debug builds, and returns it. `__curlocale_set` reads the old locale, rejects `LC_GLOBAL_LOCALE` through assertions, stores the new locale into the descriptor, and returns the old locale.

## Dependencies
Depends on `pthread.h`, `internals.h`, `<locale.h>`, `<assert.h>`, and architecture-specific thread descriptor access macros.

## Integration Points
`pthread.c` initializes the initial and manager thread locales, and `manager.c` initializes new thread descriptors to `__global_locale`. libc locale code can call these helpers to resolve thread-local locale state.

## Risks
This file assumes every thread descriptor has a valid locale pointer. Missing initialization in thread creation or fork reset would surface as assertions or null dereferences. It also relies on `THREAD_*MEM` macros being correct for TLS and non-TLS architectures.

## Test/Build Signals
Build with `__UCLIBC_HAS_XLOCALE__`, run locale switching across multiple threads, and verify a new thread inherits global locale while `__curlocale_set` affects only the calling descriptor.
