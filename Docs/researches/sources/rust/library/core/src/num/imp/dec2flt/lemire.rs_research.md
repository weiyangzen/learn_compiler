# Research: sources/rust/library/core/src/num/imp/dec2flt/lemire.rs

## Purpose

`lemire.rs` implements the Eisel-Lemire decimal-to-binary conversion algorithm. It is the high-speed middle path for finite decimal strings after the native fast path, producing a `BiasedFp` when rounding can be determined with extended fixed-width arithmetic.

## Important APIs and Data Structures

- `compute_float<F: Float>(q: i64, w: u64) -> BiasedFp` converts `w * 10^q` to biased mantissa/exponent fields.
- `power(q)` estimates the binary exponent from a decimal exponent.
- `compute_product_approx(q, w, precision)` multiplies by cached powers of five and returns low/high 64-bit words.
- `full_multiplication` wraps `u64 * u64 -> u128` splitting.

## Control Flow

`compute_float` first short-circuits values that must be zero or infinity. It normalizes the decimal mantissa, approximates scaling by a cached power of five, rejects unsafe approximation ranges with a negative exponent sentinel, computes mantissa and biased exponent, handles subnormals, applies round-to-even tie logic, normalizes carry overflow, and returns infinity if the exponent overflows.

## Dependencies

The algorithm uses `dec2flt::common::BiasedFp`, the generated `POWER_OF_FIVE_128` table and exponent bounds from `table.rs`, and floating-format constants from `Float`. It is called from `dec2flt/mod.rs`.

## Integration Points

`dec2flt::dec2flt` invokes this after parsing `Decimal`. If the parsed decimal had many significant digits, the caller compares `compute_float(q, mantissa)` and `compute_float(q, mantissa + 1)`; disagreement forces the slow path. `slow.rs` handles any `BiasedFp` returned with `p_biased < 0`.

## Risks

Rounding correctness depends on the cached table, precision mask, safe exponent window, tie-to-even detection, and subnormal shifting rules. Returning a normal-looking `BiasedFp` for an ambiguous case would bypass the exact fallback and misparse rare decimals.

## Test and Build Signals

Signals include Eisel-Lemire boundary tests for exponent limits, mantissa normalization, subnormal inputs, near-halfway decimals, and overflow-to-infinity. Cross-checking against the slow path and the external float-parse test suite is especially valuable.
