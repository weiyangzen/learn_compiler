# Research: sources/uclibc-ng/libm/s_isinf.c

## Purpose
This scalar libm file implements double isinf classification from raw exponent/mantissa bits. It is part of the fdlibm-derived double/float helper layer used by uClibc-ng libm.

## Important APIs/Data Structures
Exports detected here: `__isinf. Includes: math.h`, `math_private.h. Important helper/macros visible here: EXTRACT_WORDS`. Local coefficient or state symbols detected include none found in this file.

## Control Flow
The implementation handles IEEE-754 special cases first or near the top of the function, then selects a numerical path based on magnitude, exponent, sign, or requested integer conversion width. In this file the notable flow is that it branches on the high word and sign bit; extracts both IEEE-754 words; handles infinity inputs explicitly. Range-specific polynomial, rational, bit-reconstruction, or helper-call paths then produce the final result.

## Dependencies
The file depends on `math.h declarations and`, `when included`, `math_private.h for fdlibm bit manipulation and hidden helper prototypes. Files that call __kernel_* or __ieee754_*` helpers depend on those linked libm internals, but this report only derives behavior from the listed source file itself.

## Integration Points
The exported function(s) become part of libm's public or hidden scalar math surface. Other wrappers, long-double fallbacks, and application calls rely on these routines for IEEE special values, exception behavior, and ABI-compatible return values.

## Risks
Risks concentrate around IEEE-754 edge cases: signed zero, subnormals, infinities, NaNs, rounding-mode sensitivity, overflow/underflow signaling, and exact exception raising. Bit-manipulating files additionally depend on correct endianness and word-layout macros from `math_private.h`.

## Test/Build Signals
Build signals include successful compilation with the generic libm headers and no missing hidden helper symbols. Runtime signals should compare against known libm vectors for normal ranges and boundary values, including NaN/Inf, signed zero, subnormal inputs, and values around each range-reduction threshold used in the source.
