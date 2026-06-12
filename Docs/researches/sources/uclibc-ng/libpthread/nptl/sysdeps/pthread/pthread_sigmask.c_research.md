# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/pthread/pthread_sigmask.c

## Purpose
Provides thin syscall or signal-disposition glue needed by NPTL to expose POSIX behavior while preserving libc/internal calling conventions.

## Important APIs/data structures
Functions present: `pthread_sigmask`.

## Control flow
The wrapper translates public API arguments into the exact internal syscall or libc call shape, preserving errno conventions and NPTL-specific signal/thread coordination where needed.

## Dependencies
Local includes/dependencies: `errno.h`, `signal.h`, `pthreadP.h`, `sysdep.h`.

## Integration points
Sits between public POSIX APIs, libc private symbols, and Linux syscalls; correct errno and cancellation behavior are the main integration contracts.

## Risks
Syscall wrappers must preserve Linux negative-error conventions and POSIX errno returns without clobbering thread-local errno incorrectly.

## Test/build signals
Build signal is successful preprocessing/compilation of this 57-line file in the relevant NPTL configuration; targeted runtime coverage depends on the caller subsystem described above.
