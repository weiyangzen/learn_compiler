# Research: sources/newlib-cygwin/newlib/libc/stdlib/mprec.h

## Purpose

`mprec.h` defines the target floating-point layout, `_Bigint` representation, constants, macros, and prototypes used by mprec, dtoa, gdtoa, and strtod code.

## Important APIs/Data Structures

- `union double_union`, `U`, and `word0`/`word1` macros provide defined access to double words.
- `struct _Bigint` stores sign, word count, capacity, allocation class, and the word array.
- `struct FPI` describes an arbitrary binary floating format for gdtoa.
- Macros define exponent masks, bias, significand precision, rounding constants, powers-of-ten limits, and endian-specific layout.

## Control Flow

The header's preprocessor flow selects exactly one floating layout (`IEEE_8087`, `IEEE_MC68k`, `VAX`, or `IBM`), handles `_DOUBLE_IS_32BITS`, sets constants for exponent and fraction fields, and declares helper functions used by implementation files.

## Dependencies

`machine/ieeefp.h`, `math.h`, `float.h`, `errno.h`, `assert.h`, `sys/config.h`, `sys/types.h`, and locale internals supply target configuration and base types.

## Integration Points

Every mprec/dtoa/gdtoa source in this group depends on this header for a consistent interpretation of binary floating values and multiprecision words. It is the core portability layer for decimal conversion.

## Risks

- A wrong target layout macro breaks all floating conversions.
- Macros directly manipulate word fields, so type and aliasing assumptions must remain valid.
- Changing `_Bigint` layout or constants affects allocation, arithmetic, and ABI expectations across multiple files.

## Test/Build Signals

Build should fail if no supported floating layout is selected. Runtime validation should include dtoa/strtod round trips, endian-specific double bit tests, `_DOUBLE_IS_32BITS` configurations, and `_Bigint` arithmetic tests from `mprec.c`.
