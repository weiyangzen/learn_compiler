# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/cacheflush.c

## Purpose

This file exposes the Linux/MIPS cache flush operation when uClibc Linux-specific APIs are enabled.

## Important APIs and Data Structures

The important API is `cacheflush` implemented through `_syscall3(int, cacheflush, void *, addr, const int, nbytes, const int, op)` when `__NR_cacheflush` is available.

## Control Flow

There is no local branching beyond syscall wrapper expansion: arguments are passed to the kernel, and the generic syscall macro handles success and errno conversion.

## Dependencies

It depends on `<sys/syscall.h>` and the kernel `cacheflush` syscall number. Inclusion is controlled by `CSRC-$(UCLIBC_LINUX_SPECIFIC)` in `Makefile.arch`.

## Integration Points

It integrates with MIPS programs that generate code or manage instruction/data cache coherence directly through libc.

## Risks

Availability depends on kernel headers and configuration. The meaning of `op` is kernel/architecture-specific, so callers and tests must use MIPS constants consistently.

## Test/Build Signals

Build signals are compilation only when Linux-specific APIs are enabled and `__NR_cacheflush` exists. Runtime signals are successful flushes over executable buffers and errno behavior for invalid ranges.
