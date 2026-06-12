# Research: sources/rust/library/coretests/tests/num/dec2flt/lemire.rs

## Purpose
`lemire.rs` tests the internal Lemire decimal-to-binary floating-point computation for rounding and overflow boundaries.

## Important APIs/Data Structures
- `dec2flt::lemire::compute_float::<F>(q, w)`.
- Returned floating-point descriptor fields `p_biased` and `m`.
- `Float::INFINITE_POWER` for overflow boundary expectations.
- Helper wrappers `compute_float16`, `compute_float32`, and `compute_float64`.

## Control Flow
Each test calls `compute_float` with decimal exponent `q` and mantissa `w`, then compares the biased exponent and mantissa. Cases exercise halfway rounding near the largest exactly representable integer for each float precision, spacing changes at the next power of two, shifted mantissas with negative decimal exponents, and the boundary between the largest finite float and infinity.

## Dependencies
- Depends on private `core::num::imp::dec2flt` internals and `Float`.
- `f16` coverage is gated by `target_has_reliable_f16`.

## Integration Points
- Included by `dec2flt/mod.rs`.
- Directly validates the fast decimal conversion algorithm used before fallback paths.
- The tested rounding cases support broader parser regression tests in `parse.rs` and literal round trips in `mod.rs`.

## Risks
- Expected biased exponents and mantissas are tightly coupled to floating-point format constants.
- Boundary tests around infinity and half-even rounding are easy to regress with table or shift changes.
- Comments note typo-level wording, but behavior assertions are the important part.

## Test/Build Signals
- Passing indicates Lemire conversion preserves correct rounding for selected edge cases and saturates to infinity at the expected point.
- Failures point to algorithm constant, table, or rounding regressions.
