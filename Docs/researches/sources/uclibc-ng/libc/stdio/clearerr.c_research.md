# Research: sources/uclibc-ng/libc/stdio/clearerr.c

## Purpose
Implements locked or unlocked `clearerr` variants depending on build selector macros.

## Important APIs/Data Structures
With `__DO_UNLOCKED`, defines `clearerr_unlocked`; with threads, defines locked `clearerr`. Both clear EOF/error flags via `__CLEARERR_UNLOCKED`.

## Control Flow
Unlocked flow validates and clears flags; locked flow takes the auto stream lock around the same operation.

## Dependencies
Depends on `_stdio.h` and build macros from `clearerr_unlocked.c`/Makefile.

## Integration Points
Pairs with `clearerr_unlocked.c`, which includes this file after defining `__DO_UNLOCKED`.

## Risks
Correct symbol generation depends on thread configuration; clearing flags must not disturb buffer or orientation state.

## Test/Build Signals
Tests should set EOF/error through I/O failures, call locked and unlocked forms where available, and confirm flags clear.
