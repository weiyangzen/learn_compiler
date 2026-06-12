# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/needless_bitwise_bool.rs

## Purpose

Detects boolean `&` and `|` where lazy `&&` or `||` would be clearer and may avoid evaluating the right side.

## Important APIs/Data Structures

`check` maps `BitAnd` to `&&` and `BitOr` to `||`, requires the expression type to be `bool`, and checks that the right operand is a call/method/binary/unary expression without side effects.

## Control Flow

The lint filters to bitwise boolean operators, validates the right side is side-effect-free enough to preserve behavior under short-circuiting, recovers snippets for both operands, and suggests the lazy operator over the full expression.

## Dependencies

Depends on HIR expression categories, `can_have_side_effects`, type checking, source snippets, and Clippy diagnostics.

## Integration Points

Called by `Operators::check_expr` for binary expressions outside expansion guards.

## Risks

The side-effect analysis is conservative. It intentionally does not lint all boolean bitwise operations, especially where replacing with a lazy operator could skip effects.

## Test/Build Signals

Signals include UI tests for boolean bitwise expressions, side-effecting RHS suppression, pure RHS suggestions, non-bool bitwise operators, and macro expansions.
