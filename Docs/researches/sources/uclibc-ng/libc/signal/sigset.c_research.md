# Research: sources/uclibc-ng/libc/signal/sigset.c

## Purpose
Implements XSI `sigset`, combining disposition setting with optional signal holding.

## Important APIs/Data Structures
`sigset(int sig`, `__sighandler_t disp) returns the old handler`, `SIG_HOLD`, `or SIG_ERR; it supports SIG_HOLD` when defined.

## Control Flow
It validates inputs, handles `SIG_HOLD` by blocking the signal, otherwise installs the disposition with `sigaction`, then unblocks the signal.

## Dependencies
Depends on `<signal.h>`, `<errno.h>`, `<stddef.h>`, `and <string.h>`.

## Integration Points
Bridges older `sigset` API to `sigaction` and `sigprocmask`; interacts with `SIG_HOLD` definitions from signal headers.

## Risks
The function unblocks after setting non-hold dispositions, which can surprise callers expecting mask preservation. Invalid signals must be caught before internal sigset helpers.

## Test/Build Signals
Tests should cover `SIG_HOLD`, normal handler install, unblock side effects, and invalid inputs.
