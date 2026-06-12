# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/pthread/setxid.h

## Purpose
Provides thin syscall or signal-disposition glue needed by NPTL to expose POSIX behavior while preserving libc/internal calling conventions.

## Important APIs/data structures
Key macros/constants: `__SETXID_1`, `__SETXID_2`, `__SETXID_3`, `INLINE_SETXID_SYSCALL. Visible types/structures: xid_command`.

## Control flow
The wrapper translates public API arguments into the exact internal syscall or libc call shape, preserving errno conventions and NPTL-specific signal/thread coordination where needed.

## Dependencies
Local includes/dependencies: `pthreadP.h`, `sysdep.h`.

## Integration points
Sits between public POSIX APIs, libc private symbols, and Linux syscalls; correct errno and cancellation behavior are the main integration contracts.

## Risks
Syscall wrappers must preserve Linux negative-error conventions and POSIX errno returns without clobbering thread-local errno incorrectly.

## Test/build signals
Build signal is successful preprocessing/compilation of this 58-line file in the relevant NPTL configuration; targeted runtime coverage depends on the caller subsystem described above.
