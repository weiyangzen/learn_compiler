# Research: sources/rust/tests/ui/associated-types/assoc-type-projection-on-ref-lifetime.rs
## Purpose
This file is a associated types UI test named `assoc type projection on ref lifetime`. It exercises successful compilation/execution using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `! Regression test for https://github.com/rust-lang/rust/issues/23406`.

## Important APIs/Data Structures
- Traits: `Inner`.
- Implementations/projections: `impl Inner for &'a i32`.
- Functions: `f`, `main`.
- Associated/type aliases: `T`, `T`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.

## Dependencies
- No nonlocal dependencies are declared beyond the Rust core/std prelude and the UI test harness.

## Integration Points
- The source is expected to compile cleanly under compiletest.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.

## Test/Build Signals
- Harness directives: `@ build-pass`.
- No inline error markers; pass/fail is determined by successful compilation or execution.

