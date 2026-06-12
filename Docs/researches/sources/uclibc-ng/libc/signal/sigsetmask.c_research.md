# Research: sources/uclibc-ng/libc/signal/sigsetmask.c

## Purpose
Provides legacy BSD `sigsetmask` semantics by replacing the process signal mask from an old integer bitmask.

## Important APIs/Data Structures
The file defines `static int sigsetmask(int mask)` using `sigprocmask(SIG_SETMASK, ...)` and conversion helpers.

## Control Flow
It maps integer mask to `sigset_t`, sets the process mask, and returns the previous low-word mask.

## Dependencies
Depends on `<signal.h>` and `sigset-cvt-mask.h`.

## Integration Points
Pairs with `sigblock` and `siggetmask` for old compatibility APIs.

## Risks
Legacy integer masks drop higher signal numbers; callers mixing modern `sigset_t` and old mask APIs can lose information.

## Test/Build Signals
Tests should verify mask replacement and old mask return on low-numbered signals.
