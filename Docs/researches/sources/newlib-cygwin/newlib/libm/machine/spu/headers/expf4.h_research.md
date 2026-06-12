# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/expf4.h

## Purpose

`expf4.h` implements `_expf4`, the four-lane vector float helper for `e^x`. It uses base-two range reduction, a short Taylor series, and `_ldexpf4` scaling.

## Important APIs/Data Structures

- Public inline: `vector float _expf4(vector float x)`.
- Includes `floorf4.h` and `ldexpf4.h`.
- Constants include `log2e`, split `ln2_hi`/`ln2_lo`, and Taylor coefficients `1/2!` through `1/7!`.

## Control Flow

The function computes `n = floor(x * log2(e) + 0.5)`, subtracts `n * ln2` using high and low constants, evaluates a polynomial for `exp(r)`, adds one, converts `n` to integer exponent lanes, and scales the polynomial through `_ldexpf4`.

## Dependencies

It depends on vector floor and ldexp helpers plus SPU intrinsics made available through those headers.

## Integration Points

`expm1f4.h` calls `_expf4` for values outside its rational range, and single-precision erfc support includes this header for tail approximations.

## Risks

The Taylor degree is lower than the double path, so reduction accuracy is important. Overflow and underflow behavior is inherited from `_ldexpf4`/`_scalbnf4`. Mixed-lane inputs can exercise different exponent ranges simultaneously.

## Test/Build Signals

Build signals include successful inclusion of `floorf4.h` and `ldexpf4.h`. Runtime tests should cover residuals near zero, multiples of ln(2), large positive/negative lanes, and consumers such as `_expm1f4`.
