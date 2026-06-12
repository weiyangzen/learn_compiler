# Research: sources/newlib-cygwin/newlib/libc/stdlib/strtorQ.c

## Purpose
Packs generalized gdtoa parse results into 128-bit IEEE-style long double representation.

## Important APIs/Data Structures
Defines `ULtoQ(ULong *L, ULong *bits, Long exp, int k)` and `_strtorQ_l(...)` when long double is available and not equal to double. Uses an `FPI` with 113 mantissa bits and 15-bit exponent range.

## Control Flow
`_strtorQ_l` adjusts the `FPI` rounding field when needed, calls `_strtodg_l`, then `ULtoQ` writes zero, normal, denormal, infinity, NaN, NaN payload, and sign bits into the output buffer.

## Dependencies
Includes `mprec.h` and `gdtoa.h`; depends on `_strtodg_l` and endian macros `IEEE_MC68k` or `IEEE_8087`.

## Integration Points
Called from `strtold.c` on platforms where `LDBL_MANT_DIG == 113`. It is format-specific glue over the generic parser.

## Risks
Word order and bit masks must match the target long-double ABI. NaN payload and sign handling are especially sensitive to representation.

## Test/Build Signals
128-bit long-double builds should test normal, denormal, infinity, NaN payload, negative values, and rounding modes. This file should not contribute symbols when long double equals double.
