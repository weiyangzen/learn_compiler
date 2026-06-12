# Research: sources/newlib-cygwin/newlib/libc/include/stdbit.h

## Purpose
This C23 header declares generic bit-counting and bit-shaping functions and standard endian macros.

## Important APIs/data structures
It defines `__STDC_VERSION_STDBIT_H__`, endian macros `__STDC_ENDIAN_LITTLE__`, `__STDC_ENDIAN_BIG__`, and `__STDC_ENDIAN_NATIVE__`, plus generic macros for leading/trailing zeros and ones, first leading/trailing bit positions, bit counts, single-bit tests, bit width, bit floor, and bit ceil. Each generic macro dispatches to unsigned char, short, int, long, or long long variants.

## Control flow
The `_Generic` helper `__generic_bitfunc` selects the type-specific function at compile time. The header only declares functions; implementations are elsewhere.

## Dependencies
It includes `<sys/cdefs.h>` and relies on compiler byte-order macros `__ORDER_LITTLE_ENDIAN__`, `__ORDER_BIG_ENDIAN__`, and `__BYTE_ORDER__`.

## Integration points
C23 users include this for portable bit operations. Implementations must provide every suffixed function declared here.

## Risks
The generic macros accept only the listed unsigned integer types; signed or extended integer arguments will not dispatch. Endian macros depend on compiler predefined byte-order values.

## Test/build signals
Compile tests should call each macro with all five unsigned types. Runtime tests should validate zero inputs, all-ones inputs, powers of two, and boundary values.
