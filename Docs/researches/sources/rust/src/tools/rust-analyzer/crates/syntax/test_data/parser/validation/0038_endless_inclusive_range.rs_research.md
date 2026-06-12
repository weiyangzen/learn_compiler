# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/test_data/parser/validation/0038_endless_inclusive_range.rs

## Purpose
Validation fixture for inclusive ranges missing an end expression.

## Important APIs/data structures
Contains `0..=;` and `..=;` inside `fn main()`.

## Control flow
`validate_range_expr` checks for `RangeOp::Inclusive` with `end().is_none()` and emits an error.

## Dependencies
Depends on range expression parsing and validation tests.

## Integration points
Directly covers endless inclusive range validation.

## Risks
Parser recovery must still produce `RangeExpr` nodes for the validator to run.

## Test/build signals
Expected diagnostics are stored in the corresponding `.rast` output.
