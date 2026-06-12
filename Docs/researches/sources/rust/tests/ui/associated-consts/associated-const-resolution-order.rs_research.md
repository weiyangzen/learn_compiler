# Research: sources/rust/tests/ui/associated-consts/associated-const-resolution-order.rs
## Purpose
This file is a associated constants UI test named `associated const resolution order`. It exercises successful compilation/execution using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Check that the inherent impl is used before the trait, but that the trait`; `can still be accessed.`.

## Important APIs/Data Structures
- Traits: `MyTrait`.
- ADTs: `MyType`.
- Implementations/projections: `impl MyType`, `impl MyTrait for MyType`.
- Functions: `main`.
- Constants: `IMPL_IS_INHERENT`, `IMPL_IS_INHERENT`, `IMPL_IS_ON_TRAIT`, `IMPL_IS_INHERENT`, `IMPL_IS_ON_TRAIT`.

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

