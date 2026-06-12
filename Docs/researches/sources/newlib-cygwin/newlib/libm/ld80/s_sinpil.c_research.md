# Research: sources/newlib-cygwin/newlib/libm/ld80/s_sinpil.c

## Purpose
Implements `sinpil(long double)`, computing `sin(pi*x)` directly for Intel 80-bit long double while avoiding avoidable error from separately rounded multiplication by pi.

## Important APIs/Data Structures
Exports `sinpil`. Important data are split `pi_hi`/`pi_lo` constants, ld80 word extraction/insertion helpers, and kernel helpers `__kernel_sinpil` and `__kernel_cospil` from included headers.

## Control Flow
The function separates sign and magnitude. For `|x| < 1`, it selects sine or cosine kernels by quadrant; for `1 <= |x| < 2^63`, it removes the integer part, evaluates the fractional quadrant, and flips sign for odd integer parity. Infinities/NaNs return NaN and huge integral inputs return signed zero.

## Dependencies
Depends on `<ieeefp.h>`, `<stdint.h>`, `"../ld/fpmath.h"`, `"math.h"`, `"../ld/math_private.h"`, `"k_cospil.h"`, `"k_sinpil.h"`. It relies on `k_sinpil.h`, `k_cospil.h`, and ld80 bit layout macros.

## Integration Points
Provides the public long-double `sinpi`-style routine for ld80 libm and reuses the same kernel family as `cospil`.

## Risks
Parity extraction, quadrant selection near half-integers, tiny-input scaling, and split-pi constants are precision-sensitive. Any change to ld80 mantissa layout assumptions can break large-argument behavior.

## Test/Build Signals
Build signal is successful inclusion of both kernel headers. Tests should cover integers, half-integers, tiny values, large integral values, signs of zero, NaNs, and infinities.
