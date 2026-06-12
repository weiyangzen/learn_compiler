# Research: sources/rust/tests/ui/associated-inherent-types/candidate-with-alias.rs
## Purpose
This file is a inherent associated types UI test named `candidate with alias`. It exercises successful compilation/execution using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `A behaviour test showcasing that IAT resolution can pick the right`; `candidate even if it has an alias, if it's the only candidate.`.

## Important APIs/Data Structures
- Traits: `Identity`.
- ADTs: `Foo`, `Bar`.
- Implementations/projections: `impl Identity for T`, `impl Foo<<u8 as Identity>::Assoc>`, `impl Foo<u16>`.
- Functions: `main`.
- Associated/type aliases: `Assoc`, `Assoc`, `Inherent`, `Inherent`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.

## Dependencies
- Requires unstable feature gates: `inherent_associated_types`.

## Integration Points
- The source is expected to compile cleanly under compiletest.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@ check-pass`.
- No inline error markers; pass/fail is determined by successful compilation or execution.

