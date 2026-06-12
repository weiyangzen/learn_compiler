# Research: sources/newlib-cygwin/newlib/libm/common/fdlibm.h

## Purpose
`fdlibm.h` is the shared internal header for fdlibm-derived and newer libm code. It declares internal math kernels, IEEE entry points, floating-point bit manipulation macros, constants, and complex-number representation helpers.

## Important APIs/Data Structures
Important definitions include float classification macros, `HUGE`, `X_TLOSS`, `__ieee754_*` function declarations, `__kernel_*` declarations, `ieee_double_shape_type`, `ieee_float_shape_type`, word extraction/insertion macros, `SAFE_LEFT_SHIFT`, `SAFE_RIGHT_SHIFT`, and complex unions guarded by `_COMPLEX_H`.

## Control Flow
The header selects constants based on target float behavior such as `_FLT_LARGEST_EXPONENT_IS_NORMAL` and `_FLT_NO_DENORMALS`. It requires an IEEE endian macro and defines different double word layouts for big- and little-endian targets. When `!__OBSOLETE_MATH`, selected `__ieee754_*` names are macros to the public `exp`, `log`, and `pow` implementations.

## Dependencies
It includes `<math.h>`, `<sys/types.h>`, `<machine/ieeefp.h>`, and `math_config.h`. It depends on target headers defining IEEE endianness and on newlib integer types such as `__uint32_t` and `__int32_t`.

## Integration Points
Most common libm C files include this header for bit access, kernel prototypes, and compatibility names. It bridges older fdlibm code and the newer Arm math code by mapping some IEEE symbols to public implementations when obsolete wrappers are not used.

## Risks
Wrong endian macros cause compile-time failure or incorrect word extraction. Function prototype mismatches can affect ABI compatibility. The macro remapping of `__ieee754_exp`, `__ieee754_log`, and `__ieee754_pow` must be understood when debugging symbol references.

## Test/Build Signals
Signals include successful compilation on both big- and little-endian targets, fdlibm kernels linking with declared prototypes, and math regression tests that validate bit-level operations such as `nextafter`, classification, and argument reduction.
