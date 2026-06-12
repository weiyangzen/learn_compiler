# Research: sources/rust/src/tools/clippy/clippy_lints/src/ptr/ptr_eq.rs

## Purpose
Suggests `std::ptr::eq` or `core::ptr::eq` for raw pointer address comparisons that are currently expressed through casts.

## Important APIs/Data Structures
`check` analyzes equality/inequality comparisons. `expr_as_cast_to_usize` peels one cast to `usize`, and `peel_raw_casts` removes raw pointer casts that preserve the target type and can be replaced by the original expression.

## Control Flow
The lint skips expanded spans, optionally peels both sides from `usize` casts, requires both sides to type-check as raw pointers, then peels compatible raw casts from each side. If no cast was peeled, it returns. Otherwise it chooses `std` or `core`, builds snippets for the peeled expressions, and suggests `ptr::eq(lhs, rhs)` or its negation.

## Dependencies
Uses rustc HIR casts, typeck raw pointer and reference types, `std_or_core`, `Sugg`, and `span_lint_and_sugg`.

## Integration Points
Called from `Ptr::check_expr` only after `cmp_null` declines to lint the equality comparison.

## Risks
The lint only handles comparisons involving casts, avoiding plain raw pointer equality where `ptr::eq` may not be a clear improvement. Suggestion correctness depends on preserving target type compatibility while peeling casts.

## Test/Build Signals
Tests should cover raw-pointer-to-usize comparisons, raw casts from references, inequality negation, macro suppression, no-cast suppression, and `core`/`std` path selection.
