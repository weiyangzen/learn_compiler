# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/sigaction.c

## Purpose

This file implements MIPS `sigaction` glue for uClibc, adapting public `struct sigaction` to the kernel rt or old sigaction ABI and defining signal-restorer trampolines recognized by GDB.

## Important APIs and Data Structures

The main API is `int __libc_sigaction(int sig`, `const struct sigaction *act`, `struct sigaction *oact)`, `exported as sigaction via strong or weak aliases depending on threading. It uses struct kernel_sigaction/old_kernel_sigaction`, `SA_RESTORER`, `__syscall_rt_sigaction`, `__syscall_sigaction`, `and assembly labels __restore_rt/__restore`.

## Control Flow

When `rt_sigaction` is available, the wrapper optionally copies the action and installs the MIPS restorer for non-O32 ABIs, then calls `rt_sigaction` with the signal-mask size. The fallback path translates to/from the old kernel structure and handles errors manually. The trailing `RESTORE` macro emits exact syscall trampolines.

## Dependencies

It depends on `<signal.h>`, `<string.h>`, `<sys/syscall.h>`, `<bits/kernel_sigaction.h>`, MIPS ABI macros, and kernel syscall availability macros.

## Integration Points

It integrates public signal handling with the kernel and debugger stack unwinding. Threaded builds expose a weak `sigaction` for cancellation/thread overrides; non-threaded builds expose a strong alias.

## Risks

The restorer instruction sequence is explicitly debugger-sensitive. Mask-size mismatches return `EINVAL`, and ABI-specific restorer selection can break signal return or backtraces.

## Test/Build Signals

Build signals are compiling both rt and fallback configurations and alias visibility. Runtime signals include installing handlers, delivering signals, returning through `sigreturn`/`rt_sigreturn`, and GDB backtraces through handlers.
