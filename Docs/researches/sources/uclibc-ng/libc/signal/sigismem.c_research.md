# Research: sources/uclibc-ng/libc/signal/sigismem.c

## Purpose
Implements public `sigismember`, testing whether a validated signal number belongs to a `sigset_t`.

## Important APIs/Data Structures
`sigismember(const sigset_t *set`, `int signo) returns 1`, `0`, `or -1 and delegates to __sigismember` after validation.

## Control Flow
The flow is range/pointer validation followed by direct internal membership lookup.

## Dependencies
Depends on `<signal.h>`, `<errno.h>`, `and <stddef.h>`.

## Integration Points
Used by applications and by local signal functions that need public validation semantics; internal-only code may use `__sigismember` directly.

## Risks
Risk is off-by-one signal validation because internal helpers may assume valid signal indices; error semantics must remain POSIX-compatible.

## Test/Build Signals
Tests should verify membership for added/deleted signals and error returns for NULL, `0`, and `NSIG`.
