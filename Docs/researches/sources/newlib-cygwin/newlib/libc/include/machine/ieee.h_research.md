# Research: sources/newlib-cygwin/newlib/libc/include/machine/ieee.h

## Purpose
This header describes the bit-field layout of `long double` as `struct ieee_ext` for several mantissa widths and endian configurations.

## Important APIs/data structures
It defines `struct ieee_ext`, `EXT_IMPLICIT_NBIT` where the format has an implicit integer bit, and `EXT_TO_ARRAY32(p, a)` to extract fraction words into a 32-bit array. Layouts are selected for `LDBL_MANT_DIG` values 24, 53, 64, and 113.

## Control flow
Preprocessor branches first select the long-double precision, then choose little-endian, big-endian, or mixed-byte-order bit-field layout. ARM mixed-endian comments identify special cases where word order and byte order differ.

## Dependencies
It includes `<sys/types.h>`, `<sys/cdefs.h>`, `<machine/ieeefp.h>`, and `<float.h>`. It depends on `uint32_t`, `LDBL_MANT_DIG`, and endian markers such as `__IEEE_LITTLE_ENDIAN`.

## Integration points
Floating-point classification, conversion, and math implementation code can use this layout to inspect extended precision values. It must agree with the ABI and compiler representation of `long double`.

## Risks
Bit-field ordering is compiler- and ABI-sensitive. A wrong endian branch can misread signs, exponents, or fraction words, especially on mixed-endian ARM formats.

## Test/build signals
Tests should inspect known `long double` values for sign, exponent, and fraction extraction across supported `LDBL_MANT_DIG` values. Compile-time coverage of each target endian configuration is important.
