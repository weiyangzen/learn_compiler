# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/connect.c

## Purpose
- Cancellable socket syscall wrapper for `connect` in Linux NPTL.

## Important APIs/Data Structures
- Defines `connect` with socket address argument wrappers and emits `CANCELLABLE_SYSCALL` plus `lt_libc_hidden(connect)`.

## Control Flow
- The visible function calls the non-cancellable syscall name `__NC(connect)`; the macro then generates cancellation-point handling around the same syscall signature.

## Dependencies
- Depends on `<sys/socket.h>`, `<cancel.h>`, the architecture `__NR_*` syscall number, and `_syscall3` macro support.

## Integration Points
- Makes the POSIX socket API participate in pthread cancellation while preserving libc hidden-symbol linkage.

## Risks
- Missing syscall numbers fail the build; address union member use must match libc socket ABI; cancellation wrapper must preserve errno behavior.

## Test/Build Signals
- Signals include socket accept/connect cancellation tests, syscall-number availability for each architecture, and hidden-symbol link checks.
