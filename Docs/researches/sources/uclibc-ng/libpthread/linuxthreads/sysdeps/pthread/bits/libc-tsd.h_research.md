# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/pthread/bits/libc-tsd.h

## Purpose
Defines LinuxThreads pthread-facing declarations, macros, or libc integration types for the pthread sysdeps path.

## Important APIs/Data Structures
Important APIs/data include `_BITS_LIBC_TSD_H`, `__libc_tsd_define`, `__libc_tsd_address`, `__libc_tsd_get`, `__libc_tsd_set`, `__pthread_internal_tsd_set`, `__libc_tsd_key_t`.

## Control Flow
The file is primarily declarative: callers include it to obtain concrete pthread object layouts, public prototypes, libc lock/TSD wrappers, cancellation-safe syscall aliases, or cleanup macro expansion.

## Dependencies
Depends on LinuxThreads object layout, libc feature macros, internal pthread symbols, and selected sysdeps headers.

## Integration Points
Integrated into public pthread headers and libc/libpthread internal implementation code.

## Risks
These headers are ABI and macro sensitive. Changing layouts, constants, or wrapper semantics can break static initializers, binary compatibility, or cancellation behavior.

## Test/Build Signals
Build LinuxThreads and compile representative pthread users; test lifecycle, synchronization, cleanup, TSD, and cancellation behavior.
