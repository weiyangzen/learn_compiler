# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/modulo_one.rs

## Purpose

Detects integer remainder operations by `1` or `-1`, which either always yield zero or can panic/overflow.

## Important APIs/Data Structures

`check` filters `%` and inspects the right operand. It uses `is_integer_const` for positive one and signed-type `unsext(-1)` for negative one.

## Control Flow

For any remainder operation, the lint first reports divisor `1`. If the divisor type is signed and constant-evaluates to the all-ones representation of `-1`, it reports the panic/overflow-or-zero case.

## Dependencies

Depends on Clippy integer-constant utilities, rustc HIR/type kinds, `unsext`, and diagnostics.

## Integration Points

Called by `Operators::check_expr` for binary expressions after other arithmetic lints.

## Risks

Only literal/constant divisors recognized by `is_integer_const` are reported. The `-1` path depends on signed integer typing.

## Test/Build Signals

Signals include UI tests for `% 1`, `% -1`, signed vs unsigned divisors, constants through expressions, and non-remainder operations.
