# Research: sources/rust/src/tools/clippy/clippy_lints/src/panicking_overflow_checks.rs

## Purpose

Detects C-style unsigned overflow or underflow checks that perform overflowing arithmetic before the comparison, which can panic in debug builds.

## Important APIs/Data Structures

`PanickingOverflowChecks` is a late lint pass. `check_expr` matches comparison shapes equivalent to `a + b < a`, `a > a + b`, `a < a - b`, and `a - b > a`.

## Control Flow

The pass filters to `<` or `>`, normalizes the lesser/greater side, identifies either addition on the smaller side or subtraction on the greater side, requires all involved operands to have the same unsigned integer type, excludes external macros, and checks that the repeated operand matches by value.

## Dependencies

Depends on `eq_expr_value`, rustc HIR binary expressions, type checking, unsigned integer type kinds, macro-span checks, and diagnostics.

## Integration Points

Standalone late pass focused on overflow-check idioms; it is not part of `operators/mod.rs` despite analyzing operators.

## Risks

It only handles simple binary patterns and unsigned operands. More complex overflow checks or helper functions are intentionally not recognized.

## Test/Build Signals

Signals include UI tests for add/sub overflow patterns, signed-type exclusions, macro suppression, mismatched operands, and debug-panic messaging.
