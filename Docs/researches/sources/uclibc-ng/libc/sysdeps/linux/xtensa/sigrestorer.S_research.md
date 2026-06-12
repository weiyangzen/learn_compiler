# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/sigrestorer.S

## Purpose

Defines the Xtensa default signal restorer used by `sigaction` for returning from signal handlers.

## Important APIs/Data Structures

Exports hidden/global `__default_sa_restorer` and invokes `__NR_rt_sigreturn` through the syscall instruction.

## Control Flow

When a signal handler returns, the kernel-provided trampoline path reaches this code, which performs `rt_sigreturn` so the kernel restores the interrupted context.

## Dependencies

Depends on `<sys/syscall.h>` and the Linux Xtensa rt signal frame ABI.

## Integration Points

Integrated with `sigaction.c`, which sets `SA_RESTORER` to this symbol.

## Risks

Any instruction or symbol-address mismatch prevents normal return from signal handlers.

## Test/Build Signals

Signals are successful link with `sigaction.o` and runtime signal handler tests that return to interrupted code.
