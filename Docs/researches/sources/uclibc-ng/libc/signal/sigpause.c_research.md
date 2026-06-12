# Research: sources/uclibc-ng/libc/signal/sigpause.c

## Purpose
Implements cancellable `sigpause` variants for both modern signal-number and BSD old-mask forms.

## Important APIs/Data Structures
`__sigpause(int sig_or_mask, int is_sig)` is the shared helper; `__bsd_sigpause(int mask)` uses old-mask conversion, and `sigpause(int sig)` is exported through `CANCELLABLE_SYSCALL`.

## Control Flow
Modern mode retrieves the current mask and deletes one signal; BSD mode converts an old integer mask. Both call non-cancellable `sigsuspend` inside the cancellable wrapper.

## Dependencies
Depends on `<signal.h>`, `<cancel.h>`, `<stddef.h>`, `and sigset-cvt-mask.h`.

## Integration Points
Integrates old and X/Open APIs with uClibc cancellation machinery and the signal mask conversion helper.

## Risks
Correct cancellation behavior is subtle because the helper itself calls `__NC(sigsuspend)` while the macro wraps the public entry.

## Test/Build Signals
Tests should verify suspension with a temporarily unblocked signal, invalid signal errors, BSD-mask behavior, and thread cancellation where enabled.
