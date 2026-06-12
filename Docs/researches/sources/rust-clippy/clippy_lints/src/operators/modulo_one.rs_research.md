# Research: sources/rust-clippy/clippy_lints/src/operators/modulo_one.rs

## Purpose
Detects integer remainder by `1` or `-1`, which always yields zero or can panic/overflow for minimum signed values.

## Important APIs/Data Structures
`check` tests the operator and right operand. It uses `MODULO_ONE` diagnostics.

## Control Flow
The lint only handles `%`. It emits for right operand constant `1`, and for signed integer right operands equal to the type-correct representation of `-1`.

## Dependencies
Uses `is_integer_const`, `unsext`, rustc type information, and `span_lint`.

## Integration Points
Called from `operators/mod.rs` for binary expressions.

## Risks
Only constant right operands are detected. Signed type handling depends on the operand type rather than the left side.

## Test/Build Signals
Tests should cover signed and unsigned modulo one, signed minus one, nonconstant divisors, references, and overflow/panic diagnostic wording.
