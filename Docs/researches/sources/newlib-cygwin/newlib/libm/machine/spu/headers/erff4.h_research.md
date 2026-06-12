# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/erff4.h

## Purpose

`erff4.h` implements `_erff4`, the four-lane single-precision SPU error function. It uses a segmented polynomial table rather than the shared Taylor/continued-fraction macro path used by the double implementation.

## Important APIs/Data Structures

- Public inline: `vector float _erff4(vector float x)`.
- Segment metadata macros `SDM_ERFF4_*_START`, `*_OFF`, `*_TRUNC`, and polynomial coefficients for regions 0 through 7.
- Uses shuffle patterns to select the per-lane segment coefficients and Horner-style polynomial evaluation.

## Control Flow

The function strips sign, chooses a polynomial region from the absolute input using successive `spu_cmpabsgt` comparisons, shuffles the matching offsets, truncation corrections, and coefficients into lane-local vectors, evaluates the polynomial, clamps large magnitudes toward one, and restores the original sign so `erf(-x) = -erf(x)`.

## Dependencies

It depends only on `<spu_intrinsics.h>` among headers in this file. The implementation is self-contained but assumes SPU single precision behavior, including the stated lack of single-precision NaN support.

## Integration Points

Scalar `_erff` extracts lane 0 from this vector backend. `erfcf4.h` also includes it, linking the single-precision erf and erfc families.

## Risks

The table-driven region boundaries and coefficients dominate accuracy. Any shuffle-pattern error would select wrong coefficients per lane. Large-input clamping and absent float NaN support differ from portable IEEE expectations.

## Test/Build Signals

Build signals are successful SPU compilation of the large macro table. Runtime tests should sweep all region starts, signs, `+0`/`-0`, large clamp inputs near `3.9199876f`, and compare against a reference `erff` for four independent lanes.
