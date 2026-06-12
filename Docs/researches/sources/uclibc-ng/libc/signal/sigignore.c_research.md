# Research: sources/uclibc-ng/libc/signal/sigignore.c

## Purpose
Implements `sigignore`, setting a signal disposition to `SIG_IGN`.

## Important APIs/Data Structures
`sigignore(int sig)` builds a zeroed `struct sigaction`, assigns `sa_handler = SIG_IGN`, and calls `sigaction`.

## Control Flow
There is no local range validation; `sigaction` performs validation and error reporting.

## Dependencies
Depends on `<signal.h>`, `<string.h>`, `and <stddef.h>`.

## Integration Points
Compatibility wrapper for applications using System V/XSI signal disposition APIs.

## Risks
The handler mask and flags are zeroed; any required restart/oneshot behavior is intentionally not added. Invalid signals rely on kernel/libc `sigaction` errors.

## Test/Build Signals
Tests should ignore a catchable signal and reject `SIGKILL`/invalid values through `sigaction`.
