# Research: sources/rust/tests/ui/associated-inherent-types/assoc-inherent-private.rs
## Purpose
This file is a inherent associated types UI test named `assoc inherent private`. It exercises diagnostic output using a compact Rust test case rather than production library code.

## Important APIs/Data Structures
- ADTs: `T`, `T`.
- Implementations/projections: `impl T`, `impl T`.
- Functions: `main`.
- Associated/type aliases: `P`, `U`, `P`, `U`, `V`.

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
- Expected inline diagnostics: 2 marker(s), including `~ ERROR associated type `P` is private`, `~ ERROR associated type `P` is private`.

