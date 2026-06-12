# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/erfd2.h

## Purpose

`erfd2.h` implements `_erfd2`, the two-lane double-precision SPU error function. It combines a Taylor approximation near zero with an erfc continued-fraction tail and preserves odd symmetry for negative inputs.

## Important APIs/Data Structures

- Public inline: `vector double _erfd2(vector double x)`.
- Uses sign/absolute masks, `onehalfd`, `oned`, `approx_point` near `1.77f`, and shuffle masks for double-to-float comparison lanes.
- Calls macros `TAYLOR_ERF` and `CONTFRAC_ERFC` from `erf_utils.h`.

## Control Flow

The function separates sign and magnitude, squares the input, evaluates the Taylor erf approximation, evaluates erfc by continued fraction and converts it to `1 - erfc`, then selects the tail approximation when the rounded absolute value exceeds the switch point. It handles infinities by returning signed one, passes denorm/NaN-style values through according to `spu_testsv`, and finally ORs the original sign bit onto the result.

## Dependencies

It includes `<spu_intrinsics.h>`, `expd2.h`, `recipd2.h`, `divd2.h`, and `erf_utils.h`. The continued-fraction macro relies on those exponential, reciprocal, and division helpers.

## Integration Points

Scalar `_erf` wraps this vector function. `erfcd2.h` shares the same utility approximations, so changes to common constants affect both erf and erfc.

## Risks

The approximation switch point and special-case selection are accuracy-sensitive. The final sign OR assumes the magnitude result is nonnegative. The `spu_testsv` masks are SPU-specific and the denorm/NaN behavior described in comments should be checked against target hardware mode.

## Test/Build Signals

Compile under `__SPU__` with all included helpers available. Runtime tests should cover `+0`, `-0`, infinities, negative symmetry, NaNs/denorms, and accuracy near `1.77` where approximation paths switch.
