# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/iter_next_slice.rs

## Purpose
Detects `.iter().next()` on arrays, vectors, and slices where `.first()` or `.get(index)` is clearer. It avoids overlapping with a for-loop-specific lint.

## Important APIs/Data Structures
The entry point is `check(cx, expr, caller_expr)`. Helper `is_vec_or_array` recognizes `Vec` and array receivers. `derefs_to_slice` determines whether the caller expression dereferences to a slice.

## Control Flow
The function walks parent expressions and returns early if the expression is part of a `for` loop argument. For slice-like receivers, it handles indexing of the form `slice[start..].iter().next()` and suggests `slice.first()` for zero or `slice.get(start)` otherwise. For vectors and arrays, it suggests `receiver.first()`.

## Dependencies
Uses `clippy_utils` diagnostics, snippets, parent lookup, higher-level range extraction, and slice-deref utilities. It depends on HIR indexing forms, AST range limit data, and type-checking for `Vec`/array recognition.

## Integration Points
Invoked from method lint handling for `.next()` following `.iter()`. Emits `ITER_NEXT_SLICE`.

## Risks
The range-specific replacement is limited to literal half-open starts without an end. More complex ranges are intentionally ignored to avoid incorrect index arithmetic.

## Test/Build Signals
Relevant UI tests should include arrays, vectors, slices, `slice[n..]`, `slice[0..]`, references, and use inside `for` loops to confirm the duplicate-lint guard.
