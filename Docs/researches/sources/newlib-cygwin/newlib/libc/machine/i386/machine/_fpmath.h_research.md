# Research: sources/newlib-cygwin/newlib/libc/machine/i386/machine/_fpmath.h

## Purpose
This i386 machine math header describes the bit layout of the target `long double` representation for newlib math code.

## Important APIs/data structures
The central data structure is `union IEEEl2bits`, exposing an 80-bit extended-precision value through `bits` and `xbits` views. Macros include `LDBL_NBIT`, `mask_nbit_l`, `LDBL_MANH_SIZE`, `LDBL_MANL_SIZE`, and `LDBL_TO_ARRAY32`.

## Control flow
There is no runtime control flow. The header provides compile-time layout definitions so math routines can inspect mantissa, exponent, sign, and padding fields portably within the i386 ABI assumptions.

## Dependencies
It depends on C bit-field layout assumptions matching the i386 extended-precision ABI and on `uint32_t` being available in includers that use `LDBL_TO_ARRAY32`.

## Integration points
The integration point is newlib/libm and any machine-specific math code that includes `machine/_fpmath.h` to manipulate long-double internals.

## Risks
Risks are compiler bit-field packing differences, ABI variants where `long double` is not the expected 80-bit plus padding format, and misuse of macros without the required integer typedefs in scope.

## Test/build signals
Build signals are successful compilation of libm long-double code and numerical tests for classification, rounding, and mantissa extraction on i386 targets.
