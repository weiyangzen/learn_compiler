# Research: sources/rust/tests/ui/associated-type-bounds/all-generics-lookup.rs
## Purpose
This file is a associated type bounds UI test named `all generics lookup`. It exercises successful compilation/execution using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `This test used to fail a debug assertion since we weren't resolving the item`; `for `T::method(..)` correctly, leading to two bound vars being given the`; `index 0. The solution is to look at both generics of `test` and its parent impl.`.

## Important APIs/Data Structures
- Traits: `Trait`.
- ADTs: `Struct`.
- Implementations/projections: `impl Trait for ()`, `impl Sized`, `impl Struct<T> where T: Trait,`.
- Functions: `method`, `method`, `test`, `main`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.

## Dependencies
- Requires unstable feature gates: `return_type_notation`.

## Integration Points
- The source is expected to compile cleanly under compiletest.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Trait-solver behavior around opaque types, trait objects, or higher-ranked binders is easy to regress with normalization changes.
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@ check-pass`.
- No inline error markers; pass/fail is determined by successful compilation or execution.

