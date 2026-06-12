# Research: sources/newlib-cygwin/newlib/libm/ld128/b_tgammal.c

## Purpose
Provides an imprecise fallback `tgammal` for ld128 by forwarding to double-precision `tgamma`.

## Important APIs/Data Structures
Defines `DECLARE_IMPRECISE(tgamma)`, which creates `imprecise_tgammal(long double)` returning `tgamma(v)`, then weakly aliases it to `tgammal`. `WARN_IMPRECISE` emits a link warning when `LDBL_MANT_DIG > 53`.

## Control Flow
There is no numerical branch logic in this file; calls to `tgammal` resolve to the weak fallback unless another library supplies a stronger implementation.

## Dependencies
Includes `<float.h>` and `<math.h>`, and depends on `__weak_reference` and `__warn_references` support from the toolchain/system headers.

## Integration Points
Allows ld128 builds to expose a `tgammal` symbol even when a true quad-precision gamma implementation is absent or overridden elsewhere.

## Risks
The fallback loses advertised long-double precision and may have double-only overflow/underflow thresholds. Link-warning support may vary by target.

## Test/Build Signals
Build tests should check symbol generation and weak override behavior. Numerical tests should treat this file as intentionally imprecise and verify that link warnings appear for real long-double targets.
