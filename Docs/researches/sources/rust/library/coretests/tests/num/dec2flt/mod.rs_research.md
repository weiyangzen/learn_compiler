# Research: sources/rust/library/coretests/tests/num/dec2flt/mod.rs

## Purpose
`dec2flt/mod.rs` is the decimal-to-float test module root and contains public parsing regression tests for float literals.

## Important APIs/Data Structures
- Child modules: `decimal`, `decimal_seq`, `float`, `lemire`, and `parse`.
- `test_literal!` macro checks a polymorphic literal as `f32`, `f64`, and gated `f16`.
- Standard `.parse::<float>()`, `Debug` formatting, and scientific formatting are used as trusted round-trip strings.

## Control Flow
The macro converts a literal into string forms from `stringify!`, `Debug`, and `{:e}`, parses each into available float types, then repeats with a negative sign. Tests cover ordinary literals, algorithm-specific paths, large values, subnormals, overflow to infinity, underflow to zero, a fast-path x87-sensitive case, malformed dot/sign/whitespace inputs, `NaN`, `inf`, and massive exponents.

## Dependencies
- Depends on primitive float parsing and formatting.
- Uses `target_has_reliable_f16` gating for half-precision tests.
- Allows overflowing literals because some cases intentionally parse to infinity.

## Integration Points
- Includes the internal dec2flt submodules and provides the higher-level string parsing coverage for them.
- Connects literal formatting, standard `FromStr`, and conversion algorithms.

## Risks
- The macro requires literals that can type-check as both `f32` and `f64`; non-polymorphic additions would break it.
- String formatting is trusted as an oracle for some round-trip inputs.
- Very large and subnormal cases are sensitive to exact rounding and target float reliability.

## Test/Build Signals
- Passing indicates decimal float parsing handles normal, extreme, malformed, special, and massive-exponent inputs for supported float types.
- Failures often identify rounding, overflow/underflow, or parser validation regressions.
