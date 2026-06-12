# Research: sources/uclibc-ng/libc/signal/sigaction.c

## Purpose

`sigaction.c` implements `__libc_sigaction` and aliases it to public `sigaction` when no architecture or threading override replaces it.

## Important APIs and Data Structures

Important APIs are `__libc_sigaction` and `sigaction`. Important data structures are public `struct sigaction`, old kernel `struct old_kernel_sigaction` on legacy syscall paths, and `sigset_t` mask size validation for `rt_sigaction`.

## Control Flow

When `__NR_rt_sigaction` exists, the function calls `__syscall_rt_sigaction` with the size of `act->sa_mask` and includes a compile-time size check. Otherwise it translates between public and old kernel sigaction layouts, calls `__syscall_sigaction`, and copies old action data back to the caller.

## Dependencies

Dependencies include `<signal.h>`, `<sys/syscall.h>`, `optional <bits/kernel_sigaction.h>`, `HAVE_SA_RESTORER`, and alias/visibility macros.

## Integration Points

It integrates user-facing signal action installation with kernel syscall ABIs. The weak alias path lets thread libraries provide an override when needed.

## Risks

Risks include ABI mismatches in signal-set size, architecture-specific restorer fields, and alias strength in threaded builds. The legacy path must preserve masks and flags exactly across layout translation.

## Test and Build Signals

Build signals are architectures with and without `rt_sigaction`, threaded and non-threaded alias configurations, and arch overrides listed in `ARCH_OBJS-y`. Tests should install handlers, read old actions, use masks, and exercise invalid signal errors.
