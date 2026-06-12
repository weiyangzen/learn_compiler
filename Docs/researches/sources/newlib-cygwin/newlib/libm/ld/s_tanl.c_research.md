# Research: sources/newlib-cygwin/newlib/libm/ld/s_tanl.c

## Purpose
Implements the public `tanl(long double)` wrapper. It handles special values, short-circuits already-reduced arguments, and routes general inputs through `pi/2` reduction and the tangent kernel.

## Important APIs/data structures
The exported API is `tanl`. It uses `union IEEEl2bits`, `__ieee754_rem_pio2l()`, and `__kernel_tanl(x, y, iy)`, where `iy` selects tan versus reciprocal-cotangent behavior.

## Control flow
The function returns `x` for zero/subnormal values and NaN for NaN/infinity. For `|x| < pi/4`, it directly calls `__kernel_tanl` and reapplies the original sign. Otherwise it reduces the argument and calls the kernel with `iy = 0` for quadrants 0/2 and `iy = 1` for quadrants 1/3.

## Dependencies
Includes `math.h`, `math_private.h`, and the `ld80` or `ld128` `e_rem_pio2l.h` header based on `LDBL_MANT_DIG`.

## Integration points
This wrapper depends on precision-specific `k_tanl.c` implementations and is the shared public libm entry for all supported long double formats.

## Risks
Quadrant handling and the reciprocal branch near tangent poles are sensitive. The file documents limited randomized accuracy testing, so changes should be checked around pole-adjacent inputs.

## Test/build signals
Tests should include signed zero, subnormals, NaNs, infinities, `|x| < pi/4`, quadrant transitions, and values very close to odd multiples of `pi/2`.
