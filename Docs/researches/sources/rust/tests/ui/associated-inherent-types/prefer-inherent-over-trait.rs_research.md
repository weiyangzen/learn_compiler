# Research: sources/rust/tests/ui/associated-inherent-types/prefer-inherent-over-trait.rs
## Purpose
This file is a inherent associated types UI test named `prefer inherent over trait`. It exercises successful compilation/execution using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Ensure that prefer inherent associated types over trait associated types`; `(assuming the impl headers match and they're accessible).`; `We prefer the inherent assoc ty `Adt::Ty` (`()`) over the`; `trait assoc ty `<Adt as Trait>::Ty` (`i32`).`.

## Important APIs/Data Structures
- Traits: `associated`, `Trait`, `assoc`.
- ADTs: `Adt`.
- Implementations/projections: `impl Adt`, `impl Trait for Adt`.
- Functions: `scope`, `scope`, `main`.
- Associated/type aliases: `Ty`, `Ty`, `Ty`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.
- `match` expressions exercise pattern resolution and exhaustiveness against associated constants or projected types.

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

