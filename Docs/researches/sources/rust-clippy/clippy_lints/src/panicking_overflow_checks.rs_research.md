# Research: sources/rust-clippy/clippy_lints/src/panicking_overflow_checks.rs

## Purpose
Detects C-style unsigned overflow checks that themselves can panic in Rust debug builds, such as `a + b < a`.

## Important APIs/Data Structures
Defines `PANICKING_OVERFLOW_CHECKS` and `PanickingOverflowChecks`.

## Control Flow
`check_expr` matches `<` and `>` comparisons, normalizes the smaller side, recognizes addition or subtraction patterns, requires all operands to have the same unsigned type, excludes external macros, and verifies repeated operands with `eq_expr_value`.

## Dependencies
Uses HIR binary expressions, `eq_expr_value`, type checking, unsigned type matching, and `span_lint`.

## Integration Points
Standalone late lint pass.

## Risks
Only common syntactic overflow-check shapes are detected. It intentionally targets unsigned integer patterns.

## Test/Build Signals
Tests should include add and subtract forms, commuted addition operands, signed exclusions, type mismatches, macro exclusions, and valid checked/overflowing alternatives.
