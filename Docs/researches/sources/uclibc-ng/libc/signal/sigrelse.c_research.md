# Research: sources/uclibc-ng/libc/signal/sigrelse.c

## Purpose
Implements XSI `sigrelse`, removing one signal from the caller signal mask.

## Important APIs/Data Structures
`sigrelse(int sig)` reads the current mask, calls `sigdelset`, and writes the resulting mask with `sigprocmask(SIG_SETMASK)`.

## Control Flow
Control flow mirrors `sighold`: get mask, validate/delete via `sigdelset`, set mask.

## Dependencies
Depends on `<signal.h>` and `<stddef.h>`.

## Integration Points
Provides compatibility on top of modern `sigprocmask` and the public `sigdelset` validation wrapper.

## Risks
Same read-modify-write race profile as `sighold`; invalid signals must not alter the mask.

## Test/Build Signals
Tests should block a signal, release it, and check invalid signal propagation.
