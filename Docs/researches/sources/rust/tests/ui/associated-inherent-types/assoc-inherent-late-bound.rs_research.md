# Research: sources/rust/tests/ui/associated-inherent-types/assoc-inherent-late-bound.rs
## Purpose
This file is a inherent associated types UI test named `assoc inherent late bound`. It exercises successful compilation/execution using a compact Rust test case rather than production library code.

## Important APIs/Data Structures
- ADTs: `Foo`.
- Implementations/projections: `impl Foo<fn(&'a ())>`.
- Functions: `bar`, `main`.
- Associated/type aliases: `Assoc`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.

## Dependencies
- Requires unstable feature gates: `inherent_associated_types`.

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

