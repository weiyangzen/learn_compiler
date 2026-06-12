# Research: sources/uclibc-ng/libm/s_expm1.c

## Purpose
This scalar libm file implements exp(x)-1 accurately using argument reduction and rational correction. It is part of the fdlibm-derived double/float helper layer used by uClibc-ng libm.

## Important APIs/Data Structures
Exports detected here: `expm1. Includes: math.h`, `math_private.h. Important helper/macros visible here: GET_HIGH_WORD`, `GET_LOW_WORD`, `SET_HIGH_WORD. Local coefficient or state symbols detected include one`, `huge`, `tiny`, `o_threshold`, `ln2_hi`, `ln2_lo`, `invln2`, `Q1`, `Q2`, `Q3`, `Q4`, `Q5`, `xsb`, `k`, `t`, `hi`.

## Control Flow
The implementation handles IEEE-754 special cases first or near the top of the function, then selects a numerical path based on magnitude, exponent, sign, or requested integer conversion width. In this file the notable flow is that it branches on the high word and sign bit; extracts the high IEEE-754 word; writes a reconstructed high word. Range-specific polynomial, rational, bit-reconstruction, or helper-call paths then produce the final result.

## Dependencies
The file depends on `math.h declarations and`, `when included`, `math_private.h for fdlibm bit manipulation and hidden helper prototypes. Files that call __kernel_* or __ieee754_*` helpers depend on those linked libm internals, but this report only derives behavior from the listed source file itself.

## Integration Points
The exported function(s) become part of libm's public or hidden scalar math surface. Other wrappers, long-double fallbacks, and application calls rely on these routines for IEEE special values, exception behavior, and ABI-compatible return values.

## Risks
Risks concentrate around IEEE-754 edge cases: signed zero, subnormals, infinities, NaNs, rounding-mode sensitivity, overflow/underflow signaling, and exact exception raising. Bit-manipulating files additionally depend on correct endianness and word-layout macros from `math_private.h`.

## Test/Build Signals
Build signals include successful compilation with the generic libm headers and no missing hidden helper symbols. Runtime signals should compare against known libm vectors for normal ranges and boundary values, including NaN/Inf, signed zero, subnormal inputs, and values around each range-reduction threshold used in the source.
