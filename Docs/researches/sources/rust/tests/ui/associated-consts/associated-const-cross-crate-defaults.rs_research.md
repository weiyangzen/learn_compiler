# Research: sources/rust/tests/ui/associated-consts/associated-const-cross-crate-defaults.rs
## Purpose
This file is a associated constants UI test named `associated const cross crate defaults`. It exercises successful compilation/execution using a compact Rust test case rather than production library code.

## Important APIs/Data Structures
- ADTs: `LocalFooUseDefault`, `LocalFooOverwriteDefault`.
- Implementations/projections: `impl foolib::FooDefault for LocalFooUseDefault`, `impl foolib::FooDefault for LocalFooOverwriteDefault`.
- Functions: `main`.
- Constants: `BAR`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.

## Dependencies
- External crates declared in the source: `associated_const_cc_lib`.

## Integration Points
- The UI harness builds one or more auxiliary crates before compiling this source.
- The test integrates with separately compiled auxiliary crates through `extern crate`.
- The source participates in run-pass execution after compilation.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.

## Test/Build Signals
- Harness directives: `@ run-pass`, `@ aux-build:associated-const-cc-lib.rs`.
- No inline error markers; pass/fail is determined by successful compilation or execution.

