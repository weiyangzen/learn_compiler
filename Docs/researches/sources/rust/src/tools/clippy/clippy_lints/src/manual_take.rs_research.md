# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_take.rs

## Purpose
Detects a boolean-specific manual `mem::take` pattern and suggests `std::mem::take` or `core::mem::take`.

## Important APIs/Data Structures
`MANUAL_TAKE` is implemented by `ManualTake { msrv }`. The helper `as_const_bool` extracts boolean literals from expressions.

## Control Flow
`check_expr` matches `if cond { cond = false; BOOL1 } else { BOOL2 }` with simple path expressions for the condition and assignment target. It requires both returned booleans to be constants and different, verifies the assigned target equals the condition, checks macro context, MSRV, and std/core availability, then emits `mem::take(&mut cond)` or its negation depending on branch values.

## Dependencies
Uses `SpanlessEq`, HIR blocks/statements/assignment matching, literal parsing, `std_or_core`, MSRV `MEM_TAKE`, and source snippets.

## Integration Points
This is a standalone late expression lint. It currently integrates only with boolean defaulting because the recognized assignment is specifically `false`.

## Risks
The known limitation is narrow type support. The lint assumes the path expression can be mutably borrowed in the replacement and avoids expanded syntax contexts.

## Test/Build Signals
Tests should include positive and negated boolean results, non-path conditions, different assignment targets, macro contexts, no std/core availability, unsupported MSRV, and non-boolean/manual default cases that should not lint.
