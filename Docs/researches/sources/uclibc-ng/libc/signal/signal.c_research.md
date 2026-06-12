# Research: sources/uclibc-ng/libc/signal/signal.c

## Purpose
Implements BSD-like `signal` using `sigaction` and the restart policy tracked by `siginterrupt`.

## Important APIs/Data Structures
`signal(int sig, __sighandler_t handler)` validates handler and range, installs a handler with `sa_mask` containing `sig`, and returns the old handler. It defines global `sigset_t _sigintr` and may alias `bsd_signal`.

## Control Flow
The function rejects `SIG_ERR` and out-of-range signals, fills `struct sigaction`, uses `SA_RESTART` unless `_sigintr` contains the signal, then calls `sigaction`.

## Dependencies
Depends on `<signal.h>`, `<errno.h>`, `and <string.h>; shares _sigintr with sigintr.c`.

## Integration Points
This is the central public `signal` entry point and exposes hidden libc visibility for internal calls.

## Risks
Semantics differ from System V `sysv_signal`; restart behavior and `_sigintr` global state are compatibility-sensitive.

## Test/Build Signals
Tests should compare handler install/old handler return, invalid signals, and `siginterrupt` toggling restart behavior.
