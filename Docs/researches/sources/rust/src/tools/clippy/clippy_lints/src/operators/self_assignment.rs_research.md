# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/self_assignment.rs

## Purpose

Detects explicit self-assignments such as `a.x = a.x`, which are redundant and likely mistaken.

## Important APIs/Data Structures

`check` compares assignment left and right expressions with `eq_expr_value` and reports SELF_ASSIGNMENT with snippets for both sides.

## Control Flow

The function is invoked only for `ExprKind::Assign`. If the left and right values compare equal in the assignment syntax context, it emits a diagnostic over the full assignment.

## Dependencies

Depends on Clippy expression equality, snippet recovery, rustc HIR expressions, and diagnostics.

## Integration Points

Called by the assignment arm of `Operators::check_expr`, alongside `assign_op_pattern`.

## Risks

Deref coercions and indexing side effects are assumed not to matter, as noted by the lint documentation. Complex expression equality limitations can produce false negatives.

## Test/Build Signals

Signals include UI tests for field self-assignment, indexed expressions, derefs, non-self assignments, and macro/source snippet behavior.
