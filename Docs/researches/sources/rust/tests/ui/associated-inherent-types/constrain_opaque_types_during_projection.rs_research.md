# Research: sources/rust/tests/ui/associated-inherent-types/constrain_opaque_types_during_projection.rs
## Purpose
This file is a inherent associated types UI test named `constrain opaque types during projection`. It exercises successful compilation/execution using a compact Rust test case rather than production library code.

## Important APIs/Data Structures
- ADTs: `Foo`.
- Implementations/projections: `impl Foo<i32>`.
- Functions: `bar`, `main`.
- Associated/type aliases: `Assoc`, `Tait`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.

## Dependencies
- Requires unstable feature gates: `inherent_associated_types`, `type_alias_impl_trait`.

## Integration Points
- The source is expected to compile cleanly under compiletest.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@ check-pass`.
- No inline error markers; pass/fail is determined by successful compilation or execution.

