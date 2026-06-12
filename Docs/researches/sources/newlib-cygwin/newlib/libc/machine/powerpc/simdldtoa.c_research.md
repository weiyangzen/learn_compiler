# Research: sources/newlib-cygwin/newlib/libc/machine/powerpc/simdldtoa.c

## Purpose
Provides the PowerPC/SPE long-double conversion engine used by fixed-point and stdio formatting paths. It converts between ASCII and the local long-double union representation and classifies special values.

## Important APIs/Data Structures
Exports `_simdstrtold`, `_simdldtoa_r`, and `_simdldcheck`. The file defines the `LDPARMS` control structure plus internal extended-number arrays, precision constants, NaN/Infinity helpers, and arithmetic helpers such as `emul`, `ediv`, `esub`, `emdnorm`, and `etoasc`.

## Control Flow
Parsing flows through `_simdstrtold` into `asctoeg`, which tokenizes decimal input, handles sign/exponent, builds an extended internal value, and emits the target long-double form. Formatting flows through `_simdldtoa_r`, converts the input to internal extended form, formats digits with `etoasc`, then adjusts decimal point, exponent notation, trailing zeroes, and return-end pointers.

## Dependencies
Includes `_ansi.h`, `reent.h`, `string.h`, `stdlib.h`, `mprec.h`, and `fix64.h`; it also uses allocation for long decimal strings and the local long-double word macros from `fix64.h`.

## Integration Points
Feeds PowerPC SPE fixed-point conversion code and `vfprintf.c` fixed-point formatting through `_ufix64toa_r` and `_simdldtoa_r`. It also supplies `_simdldcheck` for the 64-bit fixed-point string converters.

## Risks
The main risks are rounding edge cases, exponent overflow/underflow, NaN/Infinity encodings, endian-sensitive word layout, and dynamic allocation in long input parsing. Because this is a local floating conversion implementation, small mistakes can affect printf/scanf-visible behavior.

## Test/Build Signals
Build coverage requires the PowerPC machine library with SPE/fixed64 support. Useful tests are decimal round-trip tests, NaN/Infinity classification, extreme exponents, long mantissas above the `REASONABLE_LEN` stack path, and fixed-point formatting paths that call `_simdldtoa_r`.
