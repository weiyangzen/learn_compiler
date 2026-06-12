# Research: sources/newlib-cygwin/newlib/libm/math/signgam.c

## Purpose
Defines the reentrant storage accessor for the historical `signgam` state used by gamma/lgamma interfaces. It bridges global-looking math state to newlib's `_REENT` structure.

## Important APIs/Data Structures
- Exports/defines: `__signgam`.

## Control Flow
There is no numerical control flow; `__signgam` returns the address of `_REENT_SIGNGAM(_REENT)` so callers can read or update the per-reentrancy sign slot.

## Dependencies
- Includes `math.h`, `reent.h`.
- References fdlibm/internal symbols: `__signgam`.

## Integration Points
- Used by gamma/lgamma wrappers that need to expose or preserve the sign of the gamma function.
- Integrates with newlib reentrancy through `_REENT` and `_REENT_SIGNGAM`.

## Risks
- Main risk is preserving fdlibm compatibility for exceptional values and rounding-sensitive coefficients.

## Test/Build Signals
- Build signal: this file should compile as part of the newlib libm archive with `fdlibm.h` visible and the configured precision guards set correctly.
- Runtime checks should include zeros, signed zeros, subnormals, infinities, NaNs, and representative accuracy points for the function family.
