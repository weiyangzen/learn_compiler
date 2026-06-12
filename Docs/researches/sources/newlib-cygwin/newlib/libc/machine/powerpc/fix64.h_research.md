# Research: sources/newlib-cygwin/newlib/libc/machine/powerpc/fix64.h

## Purpose

`fix64.h` defines PowerPC SPE long-double and 64-bit fixed-point helper layouts used by SIMD long-double conversion code.

## Important APIs and Data Structures

Important data structures are `union long_double_union`, `LONG_DOUBLE_UNION`, and `union fix64_union`. Macros map endian-specific words with `word0`-`word3`, `hiword`, and `loword`, and define long-double exponent/sign constants such as `Exp_shift`, `Exp_mask`, `Bias`, `Ebits`, and `Sign_bit`.

## Control Flow

The header has no runtime flow. Preprocessor checks select IEEE little- or big-endian layout, require exactly one floating format macro, and expose constants and word-access macros to conversion routines.

## Dependencies

It depends on `<ieeefp.h>`, `<math.h>`, `<float.h>`, `<errno.h>`, `<sys/config.h>`, endian macros, and the external functions `_simdstrtold` and `_simdldcheck`.

## Integration Points

SPE conversion sources use this header to interpret long double bit patterns and split 64-bit fixed-point values portably across endianness.

## Risks

The preprocessor line for invalid floating formats is intentionally a compile-time error but is not written as `#error`; tool behavior should be checked. Wrong endian macros invert high/low word interpretation and break conversions.

## Test and Build Signals

Build signals are clean preprocessing with exactly one supported IEEE layout. Tests should validate word macros against known long-double encodings and fixed 64-bit high/low values on both endian variants.
