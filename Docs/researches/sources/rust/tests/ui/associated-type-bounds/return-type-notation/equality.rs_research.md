# Research: sources/rust/tests/ui/associated-type-bounds/return-type-notation/equality.rs
## Purpose
This file is a associated type bounds UI test named `equality`. It exercises diagnostic output using a compact Rust test case rather than production library code.

## Important APIs/Data Structures
- Traits: `Trait`.
- Functions: `method`, `test`, `main`.
- Associated/type aliases: `notation`, `equality`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- Imports local or standard items through `use` statements: `std::future::Future`.
- Requires unstable feature gates: `return_type_notation`.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Trait-solver behavior around opaque types, trait objects, or higher-ranked binders is easy to regress with normalization changes.
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@ edition: 2021`.
- Expected inline diagnostics: 1 marker(s), including `~^ ERROR return type notation is not allowed to use type equality`.

