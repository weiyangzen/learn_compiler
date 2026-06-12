# Research: sources/valgrind/VEX/priv/host_generic_simd64.c

## Purpose

This file implements generic backend helpers for 64-bit SIMD operations and a set of related 32-bit SIMD, decimal conversion, and ARM-style division helpers. The SIMD helpers are software implementations of corresponding IR primops for cases where the instruction selector cannot emit inline host code.

## Important APIs/Data Structures

The file represents packed vector values as plain `ULong` or `UInt`. Local tuple/select helpers construct and extract 32x2, 16x4, 8x8, 16x2, and 8x4 lanes. Scalar helpers implement saturating add/subtract, multiplication, high-half multiplication, comparisons, narrowing, shifts, averages, min/max, horizontal add/subtract, and absolute byte differences.

Externally visible 64-bit SIMD helpers include add/subtract, saturating add/subtract, multiplication, comparisons, compare-not-zero, saturating and truncating narrowing, interleaving, concatenation, permutation, shifts, averages, min/max, and byte-MSB extraction. Externally visible 32-bit SIMD helpers cover 16x2 and 8x4 operations plus `Sad8Ux4`, `QAdd32S`, and `QSub32S`.

The file also exposes `h_calc_DPBtoBCD`, `h_calc_BCDtoDPB`, and signed/unsigned 32/64-bit division helpers with ARM semantics.

## Control Flow

SIMD helper flow is mostly straight-line: extract lanes with `sel*`, call a scalar helper, and reassemble with `mk*`. Saturating scalar helpers widen operands, clamp to the target type's limits, and narrow back. Comparison helpers return all-ones lanes for true and zero for false.

Permutation uses selector bytes from one operand to choose bytes from the other; `PermOrZero8x8` zeroes lanes when the selector's high bit is set. Shift helpers mask shift counts to lane width minus one to avoid undefined C behavior, while comments state out-of-range counts should have been handled earlier.

The decimal conversion helpers process five chunks: `DPBtoBCD` converts five 10-bit densely packed decimal chunks to five 12-bit BCD chunks, while `BCDtoDPB` performs the reverse using boolean equations. ARM-style division helpers return zero for division by zero and handle signed minimum divided by negative one by returning the architectural wrapped minimum value.

## Dependencies

The file includes `libvex_basictypes.h`, `main_util.h`, and `host_generic_simd64.h`. It depends on VEX integer types and conversion helpers, plus `LIKELY` and `UNLIKELY` for division edge cases.

## Integration Points

Backends call these helpers from generated code for 64-bit or 32-bit packed operations. The paired header warns not to make the 64-bit SIMD helpers regparm functions because that would break x86 instruction-selector call sequences.

The decimal helpers implement DFP primops `Iop_BCDtoDPB` and `Iop_DPBtoBCD`. The division helpers implement ARMv7/v8 UDIV and SDIV behavior, making them integration points for ARM/AArch64 instruction semantics.

## Risks

The main risks are lane packing order, signedness, and C implementation details. Signed right shifts and signed division semantics rely on compiler behavior described in comments. Shift masking avoids undefined behavior but can conceal invalid upstream shift counts.

The decimal conversion boolean equations are dense and easy to break with refactors. `mk16x2` takes parameters named `w1, w2` but packs the second argument into the low half; callers in this file use it consistently, yet the naming is potentially confusing.

## Test/Build Signals

Tests should cover each SIMD operation at lane boundaries: overflow and saturation, signed comparison boundaries, high-half multiply, narrowing edge values, permutation high-bit zeroing, shift counts near and above lane width, and byte-MSB packing. Decimal conversion should round-trip representative BCD/DPB values. Division tests should include zero divisors and signed minimum divided by negative one. Build tests should verify call ABI assumptions, especially the non-regparm warning in the header.
