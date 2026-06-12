# Research: sources/uclibc-ng/libc/signal/sigblock.c

## Purpose
Provides legacy BSD `sigblock` semantics by converting an old integer signal mask into `sigset_t` and blocking it.

## Important APIs/Data Structures
The file defines a `static int sigblock(int mask)` that calls `sigprocmask(SIG_BLOCK, ...)`; visibility depends on header/macro inclusion for deprecated interfaces.

## Control Flow
It converts the integer mask with `sigset_set_old_mask`, invokes `sigprocmask`, then converts the old set back with `sigset_get_old_mask`.

## Dependencies
Depends on `<signal.h>` and local `sigset-cvt-mask.h`.

## Integration Points
Feeds old-Linux/BSD compatibility, including `siggetmask.c` which calls `sigblock(0)`.

## Risks
Only the low word is represented by the old API, so realtime signals above the legacy mask width are not preserved in return values.

## Test/Build Signals
Tests should exercise legacy masks, verify old-mask return, and build with deprecated symbol exposure settings.
