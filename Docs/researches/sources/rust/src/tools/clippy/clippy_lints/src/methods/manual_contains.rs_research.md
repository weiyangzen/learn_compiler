# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/manual_contains.rs

## Purpose
Detects `slice.iter().any(|x| *x == value)` style patterns and suggests `slice.contains(&value)`, which is clearer and can be more efficient.

## Important APIs/Data Structures
The entry point is `check(cx, expr, recv, closure_arg)`. Helpers `try_get_eligible_arg` and `can_replace_with_contains` classify equality operands as the closure parameter or the prospective `contains` argument. `EligibleArg` stores that classification.

## Control Flow
The lint requires a non-expansion expression, a closure with one parameter, an equality comparison body, and a receiver adjusted type of `&[T]` whose element type matches the compared value. It handles closure parameters by reference, explicit derefs, local/path operands, and eager-safe expressions. It then emits `MANUAL_CONTAINS` with `receiver.contains(arg)`.

## Dependencies
Uses Clippy diagnostics, eager/lazy safety checks, pattern reference peeling, snippets, suggestion building, HIR expression analysis, and rustc slice type inspection.

## Integration Points
Called from method-chain recognition for `.iter().any(...)`. Emits the parent lint `MANUAL_CONTAINS`.

## Risks
Borrowing the contains argument is subtle. The implementation checks type equality against slice element type and uses eager-evaluation safety before rewriting expressions that are not simple paths.

## Test/Build Signals
Tests should cover `x == y` and `y == x`, referenced and dereferenced params, value paths, complex expressions, type mismatches, non-slice receivers, and macro spans.
