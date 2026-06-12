# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bdflush.c

## Purpose
Conditionally exposes the legacy Linux `bdflush` daemon-control syscall wrapper.

## Important APIs/Data Structures
Exports `bdflush(int __func, long int __data)` via `_syscall2` when `__NR_bdflush` exists.

## Control Flow
No runtime logic; syscall availability controls whether the symbol is emitted.

## Dependencies
Includes `<sys/syscall.h>` and `<sys/kdaemon.h>`.

## Integration Points
Part of Linux-specific legacy system interfaces selected by `UCLIBC_LINUX_SPECIFIC`.

## Risks
The syscall is obsolete and may be absent on modern architectures; exposing declarations without syscall support would cause unresolved symbols.

## Test/Build Signals
Compile on deprecated-syscall targets; runtime testing is generally kernel/privilege dependent and should focus on graceful `ENOSYS` or permission failures where callable.

