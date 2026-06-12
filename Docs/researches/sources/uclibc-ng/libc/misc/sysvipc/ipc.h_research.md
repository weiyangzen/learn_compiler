# Research: sources/uclibc-ng/libc/misc/sysvipc/ipc.h

## Purpose

`ipc.h` is the private coordination header for System V IPC wrappers, defining ABI flags, the optional multiplexer prototype, and operation numbers.

## Important APIs and Data Structures

Important definitions are `__IPC_64`, hidden `__syscall_ipc`, and `IPCOP_*` constants for semaphores, message queues, and shared memory. `__IPC_64` depends on deprecated syscall availability, MIPS/m68k kernel versions, word size, and Alpha handling.

## Control Flow

At preprocessing time the header selects the correct `__IPC_64` flag for the target ABI. If `__NR_ipc` exists, it declares the hidden multiplexer and defines operation codes used by fallback wrappers.

## Dependencies

It depends on `<syscall.h>`, `<bits/kernel-features.h>`, `<bits/wordsize.h>`, `architecture macros`, `and __LINUX_KERNEL_VERSION`.

## Integration Points

All SysV IPC implementation files include this header to share the same ABI flag and multiplexer operation numbers.

## Risks

An incorrect `__IPC_64` decision can corrupt IPC structure interpretation between libc and kernel. Architecture/version conditionals are particularly sensitive for compatibility with old kernels and 32-bit time layouts.

## Test/Build Signals

Build signals include successful preprocessing across architectures and direct inspection that wrapper syscalls OR `cmd` values with the expected `__IPC_64` flag.
