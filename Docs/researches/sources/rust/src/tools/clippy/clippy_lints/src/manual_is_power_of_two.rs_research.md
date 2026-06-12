# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_is_power_of_two.rs

## Purpose
Detects manual unsigned integer power-of-two checks and suggests `.is_power_of_two()`.

## Important APIs/Data Structures
`MANUAL_IS_POWER_OF_TWO` is implemented by `ManualIsPowerOfTwo { msrv }`. Helpers include `count_ones_receiver`, `is_one_less`, `is_and_minus_one`, and `unexpanded_binop_operands`. The recognized kinds are `x.count_ones() == 1`, `<T>::count_ones(x) == 1`, and `x & (x - 1) == 0`.

## Control Flow
`check_expr` only inspects unexpanded equality binary operations. It checks either operand against the `count_ones == 1` pattern or the bit-and/minus-one pattern. If the receiver is an unsigned integer and const/MSRV constraints are satisfied, `build_sugg` emits `receiver.is_power_of_two()`.

## Dependencies
Uses HIR binary and method-call matching, type resolution for unsigned integers, `SpanlessEq` for comparing repeated `x` expressions, `ty_from_hir_ty` for associated function calls, and Clippy MSRV helpers.

## Integration Points
This lint plugs into late expression checking and uses `msrvs::CONST_IS_POWER_OF_TWO` when inside const contexts. It relies on `sym::count_ones` and method names rather than full trait dispatch for some matching.

## Risks
The `x & (x - 1) == 0` form treats zero differently from mathematical power-of-two checks in some conventions, but matches Rust's standard method semantics for unsigned integers. The recognizer rejects expanded operands and non-unsigned types.

## Test/Build Signals
Tests should cover operand order, associated function syntax, const MSRV gates, signed integers, macro operands, repeated receiver equivalence, and nonzero guard variants that should not be rewritten.
