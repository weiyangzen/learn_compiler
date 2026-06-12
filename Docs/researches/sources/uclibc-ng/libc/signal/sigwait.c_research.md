# Research: sources/uclibc-ng/libc/signal/sigwait.c

## Purpose
Implements cancellable `sigwait`, using realtime `sigtimedwait` when available and a fallback handler/sigsuspend emulation otherwise.

## Important APIs/Data Structures
`sigwait(const sigset_t *set, int *sig)` is generated through `CANCELLABLE_SYSCALL`; internal `__NC(sigwait)` returns `0` with `*sig` or an error number/failure depending on path.

## Control Flow
Realtime builds loop on `EINTR` around `sigtimedwait`. Fallback builds install temporary handlers for all signals in `set`, unblock them with `sigsuspend`, restore handlers, and report the caught signal.

## Dependencies
Depends on `<signal.h>`, `<sys/syscall.h>`, `<cancel.h>`, `<string.h> or <unistd.h>` depending on feature path.

## Integration Points
Integrates POSIX waiting semantics with uClibc cancellation and signal action APIs.

## Risks
Fallback path uses a static `was_sig` and is explicitly not thread-safe; temporary handler installation can interact badly with concurrent signal disposition changes.

## Test/Build Signals
Tests should prefer realtime syscall builds, but also cover fallback behavior, interruption loops, blocked-set preconditions, and cancellation.
