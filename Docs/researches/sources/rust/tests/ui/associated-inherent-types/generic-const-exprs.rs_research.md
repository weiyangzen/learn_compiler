# Research: sources/rust/tests/ui/associated-inherent-types/generic-const-exprs.rs
## Purpose
This file is a inherent associated types UI test named `generic const exprs`. It exercises successful compilation/execution using a compact Rust test case rather than production library code.

## Important APIs/Data Structures
- ADTs: `Parent`, `Store`.
- Implementations/projections: `impl Parent<O>`, `impl Store<N>`.
- Functions: `reify`, `main`.
- Associated/type aliases: `Mapping`.
- Constants: `O`, `O`, `I`, `N`, `N`, `REIFIED`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.

## Dependencies
- Requires unstable feature gates: `inherent_associated_types`, `generic_const_exprs`.

## Integration Points
- The source is expected to compile cleanly under compiletest.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@ check-pass`.
- No inline error markers; pass/fail is determined by successful compilation or execution.

