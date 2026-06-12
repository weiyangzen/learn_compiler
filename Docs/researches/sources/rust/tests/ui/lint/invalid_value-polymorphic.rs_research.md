# Research: sources/rust/tests/ui/lint/invalid_value-polymorphic.rs

## Purpose
Exercises a specific invalid-value or invalid-argument lint path and checks the emitted diagnostic and suggestion behavior. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![feature(core_intrinsics)]
- Declared Rust items include fn generic.

## Control Flow
- Compiletest first applies directives such as compile-flags: --crate-type=lib -Zmir-enable-passes=+InstSimplify-before-inline, build-pass.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate is library-like or auxiliary; compiletest consumes its declarations from another test or checks diagnostics during compilation.

## Dependencies
- compile-flags --crate-type=lib -Zmir-enable-passes=+InstSimplify-before-inline
- Depends on rustc lint passes and compiletest expected-output comparison.
- Uses core library APIs in the test surface.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.

## Test/Build Signals
- Compiletest directives: compile-flags: --crate-type=lib -Zmir-enable-passes=+InstSimplify-before-inline, build-pass.
- Passing signal is successful compiletest execution under the selected mode and target filters.
