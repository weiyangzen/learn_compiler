# Research: sources/rust-clippy/clippy_lints/src/ptr/ptr_eq.rs

## Purpose
Suggests `std::ptr::eq` or `core::ptr::eq` when raw pointers are compared after casts.

## Important APIs/Data Structures
`check` is the main entry point. `expr_as_cast_to_usize` peels one cast to `usize`. `peel_raw_casts` removes raw pointer casts that preserve the target type.

## Control Flow
The lint skips expanded spans, optionally peels `as usize` on both sides, requires both operands to be raw pointers, peels raw/reference-to-raw casts, and only reports if some cast was actually peeled. It suggests `ptr::eq` and negates for `!=`.

## Dependencies
Uses `std_or_core`, `Sugg`, raw pointer type inspection, HIR casts, spans, and `span_lint_and_sugg`.

## Integration Points
Called from `ptr/mod.rs` after `cmp_null` declines a comparison.

## Risks
No lint is emitted for direct raw pointer comparisons without casts. The helper needs `std_or_core` to resolve a valid path.

## Test/Build Signals
Tests should include pointer-to-usize comparisons, raw casts from references, equality and inequality, direct raw pointer exclusions, expansion spans, and `core`-only contexts.
