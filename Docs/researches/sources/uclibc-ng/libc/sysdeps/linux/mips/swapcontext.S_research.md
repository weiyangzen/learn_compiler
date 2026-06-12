# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/swapcontext.S

## Purpose

This assembly file saves the outgoing context, installs the target signal mask, restores another context, and resumes it for the optional uClibc context-function API on MIPS.

## Important APIs and Data Structures

The key symbol is `__swapcontext` with a public weak alias without the leading underscores. It uses offsets from `ucontext_i.h`, MIPS register macros from `sys/asm.h` and `sys/regdef.h`, and conditionally saves/restores hard-float registers and `fcr31`.

## Control Flow

The routine builds any needed PIC frame and GP save area, accesses `uc_mcontext` register slots with generated offsets, performs `rt_sigprocmask` when signal-mask state must be saved or installed, and returns normally or jumps to the saved PC depending on the operation.

## Dependencies

It depends on `sysdep.h`, `sys/asm.h`, `sys/fpregdef.h`, `sys/regdef.h`, `ucontext_i.h`, `_NSIG8`, `and the Linux rt_sigprocmask` syscall ABI.

## Integration Points

It integrates with `getcontext`, `setcontext`, `swapcontext`, `and makecontext when UCLIBC_HAS_CONTEXT_FUNCS enables these sources in Makefile.arch`.

## Risks

The offsets must match the C `ucontext_t` layout exactly. PIC GP handling and O32 versus N32/N64 argument/register differences are fragile, and signal-mask syscall errors must route through `__syscall_error`.

## Test/Build Signals

Build signals are assembly when `UCLIBC_HAS_CONTEXT_FUNCS` is enabled and generation of `ucontext_i.h`. Runtime signals include context round trips, signal-mask preservation, hard-float register preservation, and ABI-variant tests.
