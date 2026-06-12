# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/msync.c

## Purpose
- Cancellable wrapper for `msync` memory synchronization.

## Important APIs/Data Structures
- Defines `msync` and a `CANCELLABLE_SYSCALL` wrapper with hidden libc linkage.

## Control Flow
- Calls the non-cancellable syscall form, then relies on the cancellation macro to expose cancellation-point behavior.

## Dependencies
- Depends on `<sys/mman.h>`, `<cancel.h>`, and `_syscall3` syscall macro support.

## Integration Points
- Connects mapped-file synchronization to pthread cancellation handling.

## Risks
- The source contains a `lenght` spelling in the syscall macro/type parameter while the function uses `length`; this is a build/maintenance risk even if macro expansion tolerates the token name. Semantics also depend on preserving mmap errno behavior.

## Test/Build Signals
- Signals include compiling this wrapper, mapped-file msync success/error tests, and cancellation tests for blocking sync paths.
