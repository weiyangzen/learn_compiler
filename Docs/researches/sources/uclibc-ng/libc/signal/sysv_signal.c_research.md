# Research: sources/uclibc-ng/libc/signal/sysv_signal.c

## Purpose
Implements System V style `sysv_signal`, where handlers are one-shot/non-restarting when platform flags exist.

## Important APIs/Data Structures
`__sysv_signal(int sig, __sighandler_t handler)` installs via `sigaction`; `strong_alias` exports `sysv_signal`.

## Control Flow
It validates handler and signal range, sets an empty mask, assigns `SA_ONESHOT | SA_NOMASK | SA_INTERRUPT` without `SA_RESTART`, and calls `sigaction`.

## Dependencies
Depends on `<signal.h>` and `<errno.h>`, with local fallbacks when legacy `SA_*` constants are absent.

## Integration Points
Coexists with BSD-like `signal.c` to provide explicit System V semantics for callers that request them.

## Risks
Portability depends on platform definitions of legacy flags; unsupported flags collapse to zero, changing oneshot behavior.

## Test/Build Signals
Tests should verify invalid handling and, on platforms with the flags, one-shot/non-restart behavior.
