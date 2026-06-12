# Research: sources/rust-clippy/clippy_lints/src/methods/unnecessary_fold.rs

## Purpose
Detects `fold` calls that can be replaced by `any`, `all`, `sum`, or `product`.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. `Replacement` stores replacement method metadata, including whether it takes a closure, has a generic return, or short-circuits. Helpers include `needs_turbofish`, `get_triggered_expr_span`, `check_fold_with_op`, and `check_fold_with_method`.

## Control Flow
The check requires a closure with an accumulator parameter and a literal initial value. It maps `false` plus `||` to `any`, `true` plus `&&` to `all`, `0` plus addition to `sum`, and `1` plus multiplication to `product`, also recognizing method forms like `Add::add`. It emits suggestions for the relevant span with turbofish when inference may require it.

## Dependencies
Uses HIR closure/pattern analysis, type and trait resolution, expression-use-site inspection, snippets with syntax context, and diagnostics.

## Integration Points
Emits `UNNECESSARY_FOLD` for iterator fold calls routed by the parent method lint.

## Risks
`any` and `all` short-circuit while `fold` does not, so side effects in later iterations can differ. The replacement metadata tracks this and diagnostics must stay conservative.

## Test/Build Signals
Tests should cover boolean folds, arithmetic folds, method-call operators, side-effecting closures, turbofish needs, and generic return contexts.
