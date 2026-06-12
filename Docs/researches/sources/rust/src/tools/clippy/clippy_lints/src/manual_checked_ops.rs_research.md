# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_checked_ops.rs

## Purpose
This file implements `MANUAL_CHECKED_OPS`, identifying unsigned integer division guarded by a manual nonzero check and recommending `checked_div`.

## Important APIs/Data Structures
The lint pass is `ManualCheckedOps`. `NonZeroBranch` records whether the nonzero path is the `then` or `else` branch. `UseKind` distinguishes the first divisor use as division versus another use.

## Control Flow
`check_expr` matches an `if` expression, extracts a divisor from conditions like `x != 0`, `0 < x`, or `x == 0`, requires the divisor to be unsigned, and selects the branch known to be nonzero. It then walks that branch without closures. The divisor's first use must be a division or division-assignment RHS, and all collected division LHS expressions must be unsigned. If the divisor is used earlier for something else, the lint is suppressed. Diagnostics label the guard and divisions and give a `checked_div` help.

## Dependencies
It uses HIR expression matching, unsigned type inspection, `SpanlessEq` with side-effect denial and resolution-based path comparison, `for_each_expr_without_closures`, and diagnostic labels.

## Integration Points
Standalone declared lint pass. It currently emits help rather than a concrete rewrite because restructuring the branch into `if let Some(...)` is nontrivial.

## Risks
The lint is deliberately unsigned-only to avoid signed overflow and negative-divisor semantic changes. It does not handle complex conditions or non-block branches. Equality of divisor expressions must reject side-effectful cases.

## Test/Build Signals
Tests should include `!= 0`, `0 < x`, `x == 0 { } else`, division assignment, multiple divisions, early non-division use rejection, signed integer rejection, closures ignored, and side-effectful divisor expressions.
