# Research: sources/uclibc-ng/libc/signal/sigaddset.c

## Purpose

`sigaddset.c` implements the public `sigaddset` API for adding one signal number to a `sigset_t`.

## Important APIs and Data Structures

The public API is `sigaddset(sigset_t *set, int signo)`. It validates the destination pointer and signal range, then delegates bit manipulation to the internal `__sigaddset` macro/helper.

## Control Flow

Runtime flow checks `set == NULL`, `signo <= 0`, `or signo >= NSIG; invalid inputs set EINVAL and return -1. Valid inputs call __sigaddset(set`, `signo) and return 0`.

## Dependencies

Dependencies include `<signal.h>`, `<errno.h>`, `<stddef.h>`, `NSIG`, `__set_errno`, and internal signal-set helpers from uClibc headers.

## Integration Points

It integrates standard signal-set mutation with the internal representation shared by `sigemptyset`, `sigdelset`, `sigismember`, `sigaction`, and signal-mask syscalls.

## Risks

Risks are mainly representation coupling and boundary correctness. Accepting signal zero or `NSIG` would corrupt semantics; rejecting valid realtime signals would break mask users.

## Test and Build Signals

Build signals are normal signal subsystem builds. Test signals should include null set, signal zero, `NSIG`, ordinary signals, realtime signals when available, and membership checks after addition.
