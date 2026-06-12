# Research: sources/rust/tests/ui/associated-inherent-types/bugs/wf-check-skipped.rs
## Purpose
This file is a inherent associated types UI test named `wf check skipped`. It exercises successful compilation/execution, revision-specific behavior using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `FIXME(inherent_associated_types): This should fail.`.

## Important APIs/Data Structures
- ADTs: `Foo`.
- Implementations/projections: `impl Foo`.
- Functions: `main`.
- Associated/type aliases: `Bar`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.

## Dependencies
- Requires unstable feature gates: `inherent_associated_types`.

## Integration Points
- The test is compiled in multiple named revisions, so behavior is compared across configuration variants.
- The source is expected to compile cleanly under compiletest.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@ revisions: current next`, `@[next] compile-flags: -Znext-solver`, `@ ignore-compare-mode-next-solver (explicit revisions)`, `@ known-bug: #100041`, `@ check-pass`.
- No inline error markers; pass/fail is determined by successful compilation or execution.

