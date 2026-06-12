# Research: sources/newlib-cygwin/newlib/libm/complex/cephes_subrl.c

## Purpose
This file implements Cephes-derived helper routines for long double complex trigonometric functions. It centralizes stable hyperbolic sine/cosine evaluation, pi-range reduction, and the Taylor denominator used by tangent-style functions so the public complex functions do not duplicate low-level numerical support.

## Important APIs/Data Structures
The exported helper functions are `_cchshl`, `_redupil`, `_ctansl`. Important constants and local data include `MACHEPL`, `MACHEPL`, `DP1`, `DP2`, `DP3`, `DP3`, especially split-pi constants for extended-precision reduction and machine-epsilon thresholds for series termination. The file includes `<complex.h>`, `<math.h>`, `"cephes_subrl.h"` and uses pointer output parameters for the paired cosh/sinh helper.

## Control Flow
The cosh/sinh helper branches between direct library calls for small magnitudes and an exponential formulation for larger magnitudes. The reduction helper rounds `x / pi` to the nearest integer and subtracts a split representation of pi. The tangent denominator helper folds real and imaginary parts to positive doubled magnitudes, reduces the real term modulo pi, then accumulates alternating Taylor terms until the relative term is below the precision threshold.

## Dependencies
It depends on C99 complex accessors, `<math.h>` elementary functions such as `fabs`, `exp`, `cosh`, and `sinh`, and its matching `cephes_subr*.h` declarations. It is precision-specific and is consumed by the corresponding complex tangent and inverse tangent implementations.

## Integration Points
The helpers integrate with `ctan*`, `ctanh*`, and `catan*` code paths in `newlib/libm/complex`. The header declaration is the local ABI between public complex functions and these private Cephes routines.

## Risks
The numerical behavior is sensitive to long-running Taylor loops near zeros of the denominator, split-pi constants, and overflow in the exponential branch. Any precision mismatch between the helper implementation and header prototypes can corrupt caller results, especially through pointer outputs.

## Test/Build Signals
Build signals are successful compilation through `newlib/libm/complex/Makefile.inc` with the matching header visible. Useful tests compare `ctan*`, `ctanh*`, and inverse tangent edge cases near poles, small arguments, large imaginary parts, NaNs, and infinities against a trusted libm.
