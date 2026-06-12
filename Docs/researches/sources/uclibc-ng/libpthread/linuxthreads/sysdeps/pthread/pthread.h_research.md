# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/pthread/pthread.h

## Purpose
Defines LinuxThreads pthread-facing declarations, macros, or libc integration types for the pthread sysdeps path.

## Important APIs/Data Structures
Important APIs/data include `_PTHREAD_H`, `PTHREAD_MUTEX_INITIALIZER`, `PTHREAD_RECURSIVE_MUTEX_INITIALIZER_NP`, `PTHREAD_ERRORCHECK_MUTEX_INITIALIZER_NP`, `PTHREAD_ADAPTIVE_MUTEX_INITIALIZER_NP`, `PTHREAD_COND_INITIALIZER`, `PTHREAD_RWLOCK_INITIALIZER`, `PTHREAD_RWLOCK_WRITER_NONRECURSIVE_INITIALIZER_NP`, `PTHREAD_CREATE_JOINABLE`, `PTHREAD_CREATE_DETACHED`, `PTHREAD_INHERIT_SCHED`, `PTHREAD_EXPLICIT_SCHED`, `PTHREAD_SCOPE_SYSTEM`, `PTHREAD_SCOPE_PROCESS`.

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
