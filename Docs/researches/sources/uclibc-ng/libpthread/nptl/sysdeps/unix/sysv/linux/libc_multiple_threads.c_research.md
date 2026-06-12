# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/libc_multiple_threads.c

## Purpose
- Defines libc's global multiple-thread indicator when the architecture does not store it in the thread control block.

## Important APIs/Data Structures
- Defines hidden `int __libc_multiple_threads` under libc/non-TCB configurations.

## Control Flow
- No runtime control flow; other code reads or writes this global to select single-thread fast paths.

## Dependencies
- Depends on `pthreadP.h` and `TLS_MULTIPLE_THREADS_IN_TCB` configuration.

## Integration Points
- Used by cancellation/sysdep headers and libc pthread initialization to coordinate single-thread versus multi-thread behavior.

## Risks
- If the build chooses the wrong storage model, cancellation wrappers may skip required thread-safe paths.

## Test/Build Signals
- Signals include builds for TCB and non-TCB configurations plus cancellation/locking tests before and after pthread creation.
