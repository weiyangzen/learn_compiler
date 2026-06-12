# Research: sources/rust-clippy/clippy_lints/src/loops/manual_slice_fill.rs

## Purpose
This file implements `MANUAL_SLICE_FILL`, suggesting `slice.fill(value)` for loops that manually assign the same value to every element of a slice-like collection.

## Important APIs/data structures
The entry point is `check(cx, pat, arg, body, expr, msrv)`. It recognizes two shapes: `for i in 0..slice.len() { slice[i] = value; }` and `for item in &mut slice { *item = value; }`. Helper `sugg` emits the final replacement.

## Control flow
For range loops, the checker requires a half-open `0..slice.len()` range, a block body whose peeled expression is an assignment to `slice[idx]`, the same slice path as the range receiver, a non-expanded value expression, eager-safe evaluation, `Clone` support, no use of the index inside the assigned value, the `SLICE_FILL` MSRV, and a slice-like target type. For mutable iterator loops, it requires assignment through the pattern binding and similar eager-evaluation, clone, local-use, and MSRV checks.

## Dependencies
The module depends on HIR expression matching, `switch_to_eager_eval`, `implements_trait`, `is_slice_like`, `is_local_used`, source snippets, comment detection, and MSRV gates.

## Integration points
`loops/mod.rs` calls this only if `manual_memcpy` did not trigger. The replacement spans the whole loop expression and produces a single `fill` call.

## Risks
Changing repeated assignment to `fill` evaluates the value once, so `switch_to_eager_eval` is critical. Comments inside the body make the suggestion less certain. Path equality is syntactic, so aliases and complex receivers may be missed.

## Test/build signals
Tests should cover both recognized loop forms, side-effecting assigned values, values using the index or item binding, non-Clone element types, MSRV below slice fill, comments, arrays/slices/vec-like references, and macro-expanded values.
