# Research: sources/rust/tests/ui/associated-inherent-types/candidate-with-alias-2.rs
## Purpose
This file is a inherent associated types UI test named `candidate with alias 2`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `A behaviour test showcasing that we do not normalize associated types in`; `the impl self ty when assembling IAT candidates`.

## Important APIs/Data Structures
- Traits: `Identity`.
- ADTs: `Foo`, `Bar`.
- Implementations/projections: `impl self ty when assembling IAT candidates trait Identity`, `impl Identity for T`, `impl Foo<<u8 as Identity>::Assoc>`, `impl Foo<<u16 as Identity>::Assoc>`.
- Functions: `main`.
- Associated/type aliases: `Assoc`, `Assoc`, `Inherent`, `Inherent`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.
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
- Expected inline diagnostics: 1 marker(s), including `~^ ERROR: multiple applicable items in scope`.

