# Research: sources/newlib-cygwin/newlib/libc/stdlib/dtoastub.c

## Purpose
`dtoastub.c` provides a legacy non-reentrant `__dtoa` symbol by forwarding to `_dtoa_r`.

## Important APIs/Data Structures
`__dtoa(double d, int mode, int ndigits, int *decpt, int *sign, char **rve)` is emitted outside `_REENT_ONLY` and calls `_dtoa_r(_REENT, ...)`.

## Control Flow
The wrapper passes all conversion arguments and the current reentrancy object to `_dtoa_r`, then returns its string result.

## Dependencies
It depends on `_ansi.h`, `stdlib.h`, `reent.h`, `string.h`, `_REENT`, `_dtoa_r`, and `_REENT_ONLY`.

## Integration Points
It preserves a user-visible compatibility symbol even though newlib internally calls `_dtoa_r` directly.

## Risks
The result lifetime and buffer reuse follow `_REENT`'s dtoa storage, so concurrent use through global reentrancy has the same risks as other non-reentrant APIs. `_REENT_ONLY` omits the symbol.

## Test/Build Signals
Tests should compare `__dtoa` outputs to `_dtoa_r(_REENT, ...)` and verify symbol gating in `_REENT_ONLY` builds.
