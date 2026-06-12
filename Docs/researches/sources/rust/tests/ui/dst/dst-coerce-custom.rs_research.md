# Research: sources/rust/tests/ui/dst/dst-coerce-custom.rs

## Purpose
This UI test covers dynamically sized types, unsizing coercions, pointer metadata, DST field placement, indexing, or mutation diagnostics. The file-specific focus is `dst-coerce-custom.rs` (dst coerce custom).

## Important APIs/Data Structures
- Types/traits/unions: `Bar`, `Baz`.
- Functions/methods: `get`, `main`.
- Impl blocks of interest: `Baz for i32`.
- Feature gates: `unsize`, `coerce_unsized`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- The `run-pass` directive means successful execution is part of the expected signal, not only successful type checking.
- Runtime validation includes assertions or panics such as `assert_eq!((*b.x)[0], 1)`, `assert_eq!((*b.x)[1], 2)`, `assert_eq!((*b.x)[2], 3)`, `assert_eq!((*b.x).get(), 42)`.
- The file contains 2 `unsafe` occurrence(s), usually around raw pointers, unsafe impls, extern blocks, or low-level compiler regression setup.

## Dependencies
- imports `std::ops::CoerceUnsized`, `std::marker::Unsize`.
- requires feature gates `unsize`, `coerce_unsized`.
- uses standard library APIs directly in the source.

## Integration Points
- Integrates type checking for unsized types, coercion/adjustment logic, pointer metadata, layout constraints, and diagnostics for invalid DST positions.
- Because the source is run by compiletest, runtime output or assertions are part of the integration surface.

## Risks
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- unsafe, raw-pointer, or extern setup must stay minimal so failures continue to reflect compiler behavior rather than accidental undefined behavior.
- runtime checks can become target- or backend-sensitive if output, panic, drop, or layout behavior changes.
- DST coercion and metadata diagnostics are sensitive to coercion-site classification and layout rules.

## Test/Build Signals
- Compiletest directives visible in the source: `run-pass`.
- A successful compile and run is the main pass signal.
- The source has 43 line(s), so review should focus on the local regression rather than broad project behavior.
