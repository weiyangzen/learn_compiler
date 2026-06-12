# Research: sources/newlib-cygwin/winsup/cygwin/math/tanhl.c

## Purpose
`tanhl.c` implements the long-double hyperbolic tangent using Cephes-style polynomial/rational approximations and elementary functions. It handles small inputs with a rational correction and larger finite inputs with an exponential identity.

## Important APIs/Data Structures
- `long double tanhl(long double x)` is the exported function.
- Static coefficient arrays `P[]` and `Q[]` are selected for `UNK`, `IBMPC`, or `MIEEE` long-double representations.
- `uLD` stores long-double constants in representation-specific form.
- `polevll()` and `p1evll()` evaluate the rational approximation for small magnitudes.

## Control Flow
The function optionally returns signed zero unchanged when `MINUSZERO` is enabled. NaN inputs set `_SET_ERRNO(EDOM)` and return the NaN. It computes `z = fabsl(x)`, saturates to `+1` or `-1` with `_SET_ERRNO(ERANGE)` when `z > 0.5 * MAXLOGL`, uses `exp(2*z)` and `1 - 2/(s + 1)` for `z >= 0.625`, and otherwise evaluates a rational approximation in `x*x` before adding the correction to `x`.

## Dependencies
- `cephes_mconf.h` supplies `uLD`, `MAXLOGL`, `_SET_ERRNO` defaults, polynomial helpers, and long-double math constants/macros.
- Uses `isnanl`, `fabsl`, and `expl` from the math environment.
- Compile-time representation macros choose the coefficient layout.

## Integration Points
- Provides the C99 `tanhl` libm symbol.
- Shares Cephes runtime helpers and error conventions with other long-double math functions in this directory.
- Depends on the build selecting exactly one compatible constant representation.

## Risks
- Incorrect `UNK`/`IBMPC`/`MIEEE` selection corrupts coefficient interpretation.
- The saturation threshold sets range error for very large finite arguments even though returning `1` or `-1` is mathematically expected.
- Accuracy near the branch boundary at `0.625` depends on both approximation quality and `expl`.
- `_SET_ERRNO` is a no-op unless configured, so callers may observe different errno behavior across builds.

## Test/Build Signals
- Build should compile with the intended long-double representation macros.
- Tests should cover NaN, signed zero if enabled, small values, the `0.625` boundary, large finite saturation, and odd symmetry.
- Accuracy checks should compare against high-precision references across small and medium ranges.
