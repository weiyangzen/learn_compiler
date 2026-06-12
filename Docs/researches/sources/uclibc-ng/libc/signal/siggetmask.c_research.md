# Research: sources/uclibc-ng/libc/signal/siggetmask.c

## Purpose
Implements old Linux `siggetmask` compatibility as a query of the legacy signal mask.

## Important APIs/Data Structures
`siggetmask(void)` simply returns `sigblock(0)`, relying on zero additional blocking to report the old mask.

## Control Flow
No local signal conversion occurs; it delegates to `sigblock`.

## Dependencies
Depends on `<signal.h>` with deprecated declarations hidden during this implementation.

## Integration Points
Integrates with legacy `sigblock` behavior and exposes compatibility for old applications.

## Risks
As with all old mask APIs, only the historical integer-width mask is visible.

## Test/Build Signals
Build tests need deprecated compatibility enabled; runtime tests compare with `sigprocmask` for low signal numbers.
