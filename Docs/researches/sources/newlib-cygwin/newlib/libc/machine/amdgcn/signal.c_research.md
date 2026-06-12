# Research: sources/newlib-cygwin/newlib/libc/machine/amdgcn/signal.c

## Purpose
provides a minimal AMDGCN `signal` implementation for libc linkage.

## Important APIs/Data Structures
Functions observed: `signal`. It uses `<signal.h>` handler types and `<errno.h>` for error reporting.

## Control Flow
`signal` rejects signal handling by setting `errno` and returning `SIG_ERR`, reflecting lack of target signal support in this file.

## Dependencies
Observed includes: `<errno.h>`, `<signal.h>`.

## Integration Points
This satisfies code that references `signal` while documenting through behavior that AMDGCN does not support installing handlers here.

## Risks
Portable programs may compile but fail to install handlers at runtime; callers must check for `SIG_ERR`.

## Test/Build Signals
Signals are link tests and runtime checks that `signal(...)` returns `SIG_ERR` with the expected errno on AMDGCN.
