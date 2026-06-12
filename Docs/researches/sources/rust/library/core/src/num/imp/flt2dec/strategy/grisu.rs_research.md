# Research: sources/rust/library/core/src/num/imp/flt2dec/strategy/grisu.rs

## Purpose

`grisu.rs` implements the fast Grisu3-style float-to-decimal digit-generation strategy. It handles most values quickly with fixed-size integer arithmetic and falls back to Dragon when it cannot prove correctness.

## Important APIs and Data Structures

- `format_shortest_opt` and `format_exact_opt` are fallible fast paths.
- `format_shortest` and `format_exact` wrap the optional paths with Dragon fallback.
- `CACHED_POW10`, `cached_power`, `ALPHA`, and `GAMMA` provide cached decimal scaling.
- `max_pow10_no_more_than` finds decimal digit ranges for `u32` integral parts.
- The code uses `diy_float::Fp` for normalized scaled arithmetic.

## Control Flow

Shortest mode normalizes the decoded value and its rounding bounds, scales by a cached power of ten, generates integral and fractional digits from the upper bound, then uses `round_and_weed` to decrease and validate the final digit. Exact mode normalizes and scales the exact value, limits the buffer to avoid double rounding, emits digits, and calls `possibly_round` to decide whether the approximation range is narrow enough. Public wrappers fall back to Dragon on `None`.

## Dependencies

The strategy depends on `Decoded`, `MAX_SIG_DIGITS`, `round_up`, `MaybeUninit`, `diy_float::Fp`, and `flt2dec::strategy::dragon` for fallback.

## Integration Points

High-level formatting usually uses `grisu::format_shortest` and `grisu::format_exact` through closures passed into `flt2dec/mod.rs`. Dragon fallback preserves total behavior for all finite supported floats.

## Risks

The algorithm is intentionally conservative; false negatives cost performance, but false positives produce incorrect formatting. The cached-power range, error bounds, lifetime laundering in fallback selection, and rounding/weeding predicates are high-risk areas.

## Test and Build Signals

Signals include shortest-format correctness over random floats, exact/fixed precision tests, fallback coverage, values near powers of ten, subnormals, and cases with large mantissas that exceed the fast path's precision assumptions. Comparing Grisu output against Dragon is a strong validation approach.
