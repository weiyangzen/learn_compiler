# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/aarch64/fork.c

## Purpose
Provides thin syscall or signal-disposition glue needed by NPTL to expose POSIX behavior while preserving libc/internal calling conventions.

## Important APIs/data structures
Key macros/constants: `ARCH_FORK`.

## Control flow
The wrapper translates public API arguments into the exact internal syscall or libc call shape, preserving errno conventions and NPTL-specific signal/thread coordination where needed.

## Dependencies
Local includes/dependencies: `sched.h`, `signal.h`, `sysdep.h`, `tls.h`, `../fork.c`.

## Integration points
Sits between public POSIX APIs, libc private symbols, and Linux syscalls; correct errno and cancellation behavior are the main integration contracts.

## Risks
Syscall wrappers must preserve Linux negative-error conventions and POSIX errno returns without clobbering thread-local errno incorrectly.

## Test/build signals
Build signal is successful preprocessing/compilation of this 11-line file in the relevant NPTL configuration; targeted runtime coverage depends on the caller subsystem described above.
