# Research: sources/rust/tests/ui/dst/dst-index-fail.rs

## Purpose
This UI test covers dynamically sized types, unsizing coercions, pointer metadata, DST field placement, indexing, or mutation diagnostics. The file-specific focus is `dst-index-fail.rs` (dst index fail). It carries expected diagnostics such as `ERROR cannot move out of index of `S``, `ERROR E0161`, `ERROR cannot move out of index of `T``.

## Important APIs/Data Structures
- Types/traits/unions: `S`, `T`, `Output`.
- Functions/methods: `index`, `main`.
- Constants/statics: `static x`.
- Impl blocks of interest: `Index<usize> for S`, `Index<usize> for T`.
- Attributes/directives in code: `derive`.
- Expected diagnostics: `ERROR cannot move out of index of `S``, `ERROR E0161`, `ERROR cannot move out of index of `T``.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 3 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- imports `std::ops::Index`, `std::fmt::Debug`.
- uses standard library APIs directly in the source.

## Integration Points
- Integrates type checking for unsized types, coercion/adjustment logic, pointer metadata, layout constraints, and diagnostics for invalid DST positions.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- DST coercion and metadata diagnostics are sensitive to coercion-site classification and layout rules.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 3 marker(s) are present.
- The source has 37 line(s), so review should focus on the local regression rather than broad project behavior.
