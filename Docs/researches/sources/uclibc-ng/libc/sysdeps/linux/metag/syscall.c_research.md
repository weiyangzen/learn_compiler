# Research: sources/uclibc-ng/libc/sysdeps/linux/metag/syscall.c

## Purpose

This file implements the Meta architecture variadic `syscall` entry point for uClibc, allowing callers to pass a raw Linux syscall number plus up to six long arguments.

## Important APIs and Data Structures

The exported API is `long syscall(long sysnum`, `long arg1`, `...`, `long arg6). It uses register variables bound to Meta data registers D1Ar1`, `D0Ar2`, `D1Ar3`, `D0Ar4`, `D1Ar5`, `D0Ar6`, `and D0Ar1`, `plus the inline SWITCH #0x440001 trap. Error handling uses __syscall_error after testing for the Linux [-4095`, `-1]` errno range.

## Control Flow

The function copies the raw syscall number and six variadic arguments into fixed registers, executes the Meta software interrupt, records the result from `D0Ar1`, returns it directly on success, and branches to `__syscall_error` for negative kernel errno values.

## Dependencies

It depends on `<sys/syscall.h> for syscall numbers`, `<errno.h> and <features.h> for uClibc error plumbing`, `<sys/types.h>` for public type context, and the Meta Linux syscall ABI.

## Integration Points

Generic libc code and applications that call `syscall(2)` use this as the architecture-specific backend. It must stay consistent with `bits/syscalls.h` and assembly wrappers using the same Meta trap ABI.

## Risks

Register binding mistakes corrupt syscall arguments silently. The errno range check must match Linux kernel conventions, and the Meta trap immediate is ABI-sensitive. Because arguments are read from a variadic list, type width assumptions matter on this 32-bit port.

## Test/Build Signals

Build signals are successful compilation of the Meta sysdeps object and link resolution of `syscall` and `__syscall_error`. Runtime signals are simple raw syscalls such as `getpid`, invalid syscall errno propagation, and argument-order tests such as `write` or `mmap` wrappers.
