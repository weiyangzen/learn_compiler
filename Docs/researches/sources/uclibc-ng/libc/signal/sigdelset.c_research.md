# Research: sources/uclibc-ng/libc/signal/sigdelset.c

## Purpose
Provides the POSIX `sigdelset` wrapper for removing one signal number from a signal set.

## Important APIs/Data Structures
`sigdelset(sigset_t *set, int signo)` validates `set` and `1 <= signo < NSIG`, calls `__sigdelset`, returns `0`, and exposes a hidden libc definition.

## Control Flow
A single guard rejects NULL sets and out-of-range signals with `EINVAL`; successful paths mutate the set in place.

## Dependencies
Depends on `<signal.h> for NSIG and __sigdelset`, `<errno.h>`, `and <stddef.h>`.

## Integration Points
This wrapper is called by higher-level files such as `sigrelse.c`, `sigpause.c`, `and sigfillset.c`, and also backs normal public libc use.

## Risks
Changing bounds would affect unmasking behavior across many signal APIs; hidden visibility must stay aligned with internal calls expecting PLT avoidance.

## Test/Build Signals
Tests should delete valid present and absent signals, reject `0`, `NSIG`, `and NULL`, `and verify internal callers still build with libc_hidden_def`.
