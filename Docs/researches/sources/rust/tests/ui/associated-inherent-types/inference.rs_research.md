# Research: sources/rust/tests/ui/associated-inherent-types/inference.rs
## Purpose
This file is a inherent associated types UI test named `inference`. It exercises successful compilation/execution, revision-specific behavior using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Testing inference capabilities.`; `Inferred via the Self type of the impl.`; `Inferred via the RHS:`.

## Important APIs/Data Structures
- ADTs: `Container`, `Wrapped`.
- Implementations/projections: `impl Container<u32>`, `impl Container<Any>`, `impl Container<(T, ())>`.
- Functions: `main`.
- Associated/type aliases: `Sink`, `Thing`, `Output`, `of`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.

## Dependencies
- Imports local or standard items through `use` statements: `std::convert::identity`.
- Requires unstable feature gates: `inherent_associated_types`.

## Integration Points
- The test is compiled in multiple named revisions, so behavior is compared across configuration variants.
- The source is expected to compile cleanly under compiletest.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@ check-pass`, `@ revisions: current next`, `@ ignore-compare-mode-next-solver (explicit revisions)`, `@[next] compile-flags: -Znext-solver`.
- No inline error markers; pass/fail is determined by successful compilation or execution.

