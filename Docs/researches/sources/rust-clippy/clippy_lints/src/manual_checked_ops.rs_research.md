# Research: sources/rust-clippy/clippy_lints/src/manual_checked_ops.rs

## Purpose
Implements `MANUAL_CHECKED_OPS`, detecting unsigned integer zero checks before division and recommending `checked_div`.

## Important APIs/Data Structures
`NonZeroBranch` identifies whether the guarded division is in `then` or `else`; `UseKind` tracks whether the first divisor use is a division or some other use. Helpers parse zero-check conditions, select branch blocks, and check unsigned integer types.

## Control Flow
`check_expr` matches an `if` with a zero/nonzero divisor condition, restricts to unsigned divisor types, and scans the relevant branch without entering closures. It records divisions or `/=` by the guarded divisor and aborts if the divisor is used for something else before the first division. Diagnostics label the check and division spans and provide a help message rather than an automatic rewrite.

## Dependencies
Uses `SpanlessEq` with side-effect denial and path resolution, `for_each_expr_without_closures`, HIR binary/assignment operations, integer literal detection, and type checking.

## Integration Points
Standalone late lint over expressions. It integrates with HIR block selection and avoids signed integer semantics because `checked_div` has extra overflow behavior for signed division.

## Risks
The pass is intentionally conservative and may miss valid refactors with complex guards or non-block branches. It provides no machine fix because restructuring control flow requires binding the checked result.

## Test/Build Signals
Tests should cover `!= 0`, `0 < x`, `== 0` with else branches, `/` and `/=`, early non-division uses, signed suppression, closures, and multiple division labels.
