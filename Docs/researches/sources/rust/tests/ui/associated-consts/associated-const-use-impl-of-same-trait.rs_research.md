# Research: sources/rust/tests/ui/associated-consts/associated-const-use-impl-of-same-trait.rs
## Purpose
This file is a associated constants UI test named `associated const use impl of same trait`. It exercises successful compilation/execution using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `The main purpose of this test is to ensure that different impls of the same`; `trait can refer to each other without setting off the static recursion check`; `(as long as there's no actual recursion).`.

## Important APIs/Data Structures
- Traits: `can`, `Foo`.
- ADTs: `IsFoo1`, `IsFoo2`.
- Implementations/projections: `impl Foo for IsFoo1`, `impl Foo for IsFoo2`.
- Functions: `main`.
- Constants: `BAR`, `BAR`, `BAR`.
- Statics: `recursion`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.

## Dependencies
- No nonlocal dependencies are declared beyond the Rust core/std prelude and the UI test harness.

## Integration Points
- The source participates in run-pass execution after compilation.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.

## Test/Build Signals
- Harness directives: `@ run-pass`.
- No inline error markers; pass/fail is determined by successful compilation or execution.

