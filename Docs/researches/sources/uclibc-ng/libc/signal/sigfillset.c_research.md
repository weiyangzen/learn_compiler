# Research: sources/uclibc-ng/libc/signal/sigfillset.c

## Purpose
Implements `sigfillset`, initializing a signal set to all maskable application signals.

## Important APIs/Data Structures
`sigfillset(sigset_t *set)` calls `__sigfillset`, then removes implementation-reserved `SIGCANCEL` and `SIGSETXID` when those native-thread signals exist.

## Control Flow
The active path fills the set and conditionally deletes reserved thread-management signals before returning `0`; NULL validation is disabled by preprocessor.

## Dependencies
Depends on `<signal.h>` and optionally `<pthreadP.h>` for native thread reserved signal numbers.

## Integration Points
Used wherever libc or applications need a full mask while preserving internal thread cancellation/setxid machinery.

## Risks
Reserved signal exclusion is critical; including cancellation signals could deadlock or break thread cancellation. NULL remains unchecked.

## Test/Build Signals
Tests should confirm ordinary signals are present and `SIGCANCEL`/`SIGSETXID` are absent under native-thread builds.
