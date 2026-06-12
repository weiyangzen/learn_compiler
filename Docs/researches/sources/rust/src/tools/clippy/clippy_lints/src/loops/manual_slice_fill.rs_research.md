# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/manual_slice_fill.rs

## Purpose
This file detects loops that fill every element of a slice-like collection with the same value and suggests `slice.fill(value)`.

## Important APIs/Data Structures
The entry point is `check(cx, pat, arg, body, expr, msrv)`. It recognizes two shapes: index assignment over `0..slice.len()` and mutable reference iteration over `&mut slice`.

## Control Flow
For range loops, it requires a half-open range starting at integer zero, ending in `slice.len()`, and a body assigning `slice[index] = value`. It verifies the `len()` receiver and assignment base refer to the same path, the value has no expansion/side-effect concerns, the index is not used in the assigned value, the element type supports `Clone`, MSRV supports `slice::fill`, and the target is slice-like. For `for item in &mut slice`, it matches `*item = value` under similar side-effect and trait gates.

## Dependencies
It uses `higher::Range`, HIR path/index matching, `switch_to_eager_eval`, `implements_trait`, `is_slice_like`, local-use analysis, comment detection, snippets, and MSRV utilities.

## Integration Points
Called by `Loops::check_for_loop` only if `manual_memcpy` did not already lint. It reports `MANUAL_SLICE_FILL` from `loops/mod.rs`.

## Risks
The lint deliberately avoids values that may be lazy/side-effectful or depend on the loop index/item. Trait checks must be precise because `fill` clones the provided value. Commented bodies reduce applicability.

## Test/Build Signals
Coverage should include arrays, slices, Vecs, `&mut` iteration, index-dependent RHS rejection, non-Clone elements, macro RHS rejection, comments, MSRV gating, and loops that do not cover the whole slice.
