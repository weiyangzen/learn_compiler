# Research: sources/uclibc-ng/libc/misc/sysvipc/__syscall_ipc.c

## Purpose

`__syscall_ipc.c` defines the hidden legacy System V IPC multiplexer wrapper when the target architecture exposes `__NR_ipc`.

## Important APIs and Data Structures

The important API is hidden `__syscall_ipc(unsigned int call, long first, long second, long third, void *ptr, void *fifth)`. It maps `__NR___syscall_ipc` to `__NR_ipc` and uses `_syscall6` to generate the wrapper.

## Control Flow

When `__NR_ipc` is defined, including `ipc.h` supplies the prototype and operation numbers, and `_syscall6` emits the six-argument syscall stub. When `__NR_ipc` is absent, this file contributes no function.

## Dependencies

It depends on `<sys/syscall.h>`, `ipc.h`, `_syscall6`, and architecture syscall-number definitions.

## Integration Points

The file integrates older multiplexed-kernel IPC ABIs with the higher-level message queue, semaphore, and shared-memory wrappers that fall back to `__syscall_ipc` when direct syscalls are unavailable.

## Risks

The symbol only exists on architectures with `__NR_ipc`; fallback code in other files must only call it under matching preprocessor conditions. Argument packing must match each IPC operation's legacy ABI.

## Test/Build Signals

Build signals are conditional emission of `__syscall_ipc.o`. Tests require an architecture or configuration where direct IPC syscalls are absent and the multiplexer path is exercised.
