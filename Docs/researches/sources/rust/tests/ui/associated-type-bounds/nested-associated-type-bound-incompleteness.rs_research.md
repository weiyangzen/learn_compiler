# Research: sources/rust/tests/ui/associated-type-bounds/nested-associated-type-bound-incompleteness.rs
## Purpose
This file is a associated type bounds UI test named `nested associated type bound incompleteness`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Demonstrates a mostly-theoretical inference guidance now that we turn the where`; `clause on `Trait` into an item bound, given that we prefer item bounds somewhat`; `greedily in trait selection.`.

## Important APIs/Data Structures
- Traits: `selection`, `Bound`, `Trait`, `Other`.
- Implementations/projections: `impl Bound<T> for U`.
- Functions: `impls_trait`, `foo`, `main`.
- Associated/type aliases: `Assoc`, `Assoc`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- No nonlocal dependencies are declared beyond the Rust core/std prelude and the UI test harness.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.

## Test/Build Signals
- Expected inline diagnostics: 1 marker(s), including `~^ ERROR mismatched types`.

