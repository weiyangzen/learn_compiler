# Research: sources/rust-clippy/clippy_lints/src/methods/vec_resize_to_zero.rs

## Purpose
Detects `Vec::resize(0, value)` and suggests `clear()`.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`, receiving the call expression, receiver, and arguments.

## Control Flow
The check verifies a resize call with first argument equal to zero on a vector-like receiver. It emits a suggestion to replace the call with `<recv>.clear()`, avoiding evaluation of the unused fill value.

## Dependencies
Uses HIR literal/constant checks, type inspection, snippets, and diagnostics.

## Integration Points
Emits `VEC_RESIZE_TO_ZERO` from the methods lint module.

## Risks
`resize(0, expr)` evaluates `expr` before the call, while `clear()` does not. The lint must account for side effects in the fill argument or keep applicability conservative.

## Test/Build Signals
Tests should include literal zero, nonzero sizes, side-effecting fill values, vectors versus custom resize methods, and suggestion spans.
