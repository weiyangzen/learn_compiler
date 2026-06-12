# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/erfcf4.h

## Purpose

`erfcf4.h` implements `_erfcf4`, the four-lane single-precision SPU complementary error function. It uses segmented polynomial approximations and supports erfc-specific large-tail behavior.

## Important APIs/Data Structures

- Public inline: `vector float _erfcf4(vector float x)`.
- Region macros `SDM_ERFCF4_*` describe starts, offsets, truncation corrections, and coefficients for regions 0 through 7.
- Includes `erff4.h`, `erf_utils.h`, `recipf4.h`, `expf4.h`, and `divf4.h`.

## Control Flow

The function computes absolute values, chooses region-specific coefficients by comparison and shuffle pattern, evaluates the selected polynomial for positive magnitudes, adjusts negative inputs toward `2 - erfc(abs(x))`, and clamps very large positive values to zero using the single-precision tail threshold near `10.0542f`.

## Dependencies

It depends on SPU intrinsics and the included single-precision erf, reciprocal, exponential, division, and erf utility headers. Some included helpers support approximation alternatives and shared constants even though the visible body is dominated by local tables.

## Integration Points

Scalar `_erfcf` wraps this vector backend. It is also part of the single-precision error-function cluster with `_erff4` and shared utility code.

## Risks

The long coefficient table is error-prone and region-sensitive. The implementation has SPU-specific assumptions for infinities and no portable single-precision NaN handling. Tail clamping can hide small nonzero reference values above the threshold.

## Test/Build Signals

Build tests should compile all included helpers together. Runtime tests should cover region boundaries, `+0`, `-0`, positive and negative infinities, negative identity `erfc(-x)`, and tail inputs around `10.0542f`.
