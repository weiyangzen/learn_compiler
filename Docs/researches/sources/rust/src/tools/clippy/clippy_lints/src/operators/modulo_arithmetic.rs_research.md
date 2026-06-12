# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/modulo_arithmetic.rs

## Purpose

Implements the MODULO_ARITHMETIC restriction lint for `%` operations where negative operands may make remainder semantics surprising across languages.

## Important APIs/Data Structures

`check` filters remainder expressions. `OperandInfo` records constant string representation, negativity, and integral-vs-float status. Helpers include `used_in_comparison_with_zero`, `analyze_operand`, `floating_point_operand_info`, `might_have_negative_value`, `check_const_operands`, and `check_non_const_operands`.

## Control Flow

If configured to allow `%` comparisons to zero, the lint first suppresses those parent comparison shapes. It tries to evaluate both operands as constants; opposite signs produce a targeted diagnostic. Otherwise, if the left operand's type may be signed or floating-point, it emits a broader warning.

## Dependencies

Depends on Clippy const evaluation, sign extension, HIR parent lookup, rustc type information, formatting, and diagnostics.

## Integration Points

Called for binary `%` and assign-op `%=` from `Operators::check_expr`, with the comparison-to-zero allowance passed from configuration.

## Risks

The nonconstant path is intentionally conservative and can warn whenever sign is possible. Constant unsigned operands omit string representations because sign diagnostics are irrelevant.

## Test/Build Signals

Signals include UI tests for signed constants with different signs, floats, unsigned operands, comparison-to-zero configuration, and assign-op remainder.
