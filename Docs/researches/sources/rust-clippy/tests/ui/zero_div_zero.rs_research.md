# Research: sources/rust-clippy/tests/ui/zero_div_zero.rs

## Purpose
Tests detection of literal floating-point `0.0 / 0.0` expressions that produce NaN.

## Important APIs/Data Structures
Primary lint: `clippy::zero_divided_by_zero`. Uses `f32` and `f64` float literals and local zero variables.

## Control Flow
Literal zero divided by literal zero variants trigger diagnostics; variable-based zeros and nonzero numerator/denominator controls do not.

## Dependencies
Depends on float literal type inference and Clippy constant-pattern matching.

## Integration Points
Validates a narrow lint that intentionally does not propagate constants through locals.

## Risks
Widening the lint may require full const evaluation and could introduce false positives.

## Test/Build Signals
Expected diagnostics appear on literal NaN expressions only.
