# Research: sources/rust/tests/ui/associated-inherent-types/not-found-unsatisfied-bounds-0.rs
## Purpose
This file is a inherent associated types UI test named `not found unsatisfied bounds 0`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Regression test for issue #104251.`.

## Important APIs/Data Structures
- Traits: `bounds`, `bounds`.
- ADTs: `Container`, `Duple`.
- Implementations/projections: `impl Container<T>`, `impl Duple<T, U>`.
- Functions: `main`.
- Associated/type aliases: `Yield`, `Combination`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- Requires unstable feature gates: `inherent_associated_types`.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Expected inline diagnostics: 2 marker(s), including `~ ERROR the associated type `Yield` exists for `Container<[u8]>`, but its trait bounds were not satisfied`, `~ ERROR the associated type `Combination` exists for `Duple<String, Rc<str>>`, but its trait bounds were not satisfied`.

