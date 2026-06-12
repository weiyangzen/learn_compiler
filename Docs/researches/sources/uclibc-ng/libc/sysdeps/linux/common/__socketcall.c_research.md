# Research: sources/uclibc-ng/libc/sysdeps/linux/common/__socketcall.c

## Purpose
Defines the legacy Linux `__socketcall` demultiplexer wrapper on architectures that still expose `__NR_socketcall`.

## Important APIs/Data Structures
Exports `__socketcall(int call, unsigned long *args)` via `_syscall2` when `__NR_socketcall` exists.

## Control Flow
There is no runtime branching; the preprocessor either emits the wrapper or leaves the file empty for architectures with direct socket syscalls.

## Dependencies
Includes `<sys/syscall.h>` and `<sys/socket.h>` when enabled.

## Integration Points
Used by socket wrapper implementations on older multiplexed-syscall architectures.

## Risks
Removing or misguarding this wrapper breaks legacy architectures, while enabling it on direct-syscall architectures can produce unavailable syscall references.

## Test/Build Signals
Compile for an architecture with `__NR_socketcall` and one without; socket smoke tests should exercise connect/bind/send/recv paths on the multiplexed target.

