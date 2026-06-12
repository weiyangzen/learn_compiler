# Research: sources/rust/tests/ui/associated-type-bounds/missing-trait-bound-for-assoc-fails.rs
## Purpose
This file is a associated type bounds UI test named `missing trait bound for assoc fails`. It exercises diagnostic output using a compact Rust test case rather than production library code.

## Important APIs/Data Structures
- Functions: `foo`, `main`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- No nonlocal dependencies are declared beyond the Rust core/std prelude and the UI test harness.

## Integration Points
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.

## Test/Build Signals
- Expected inline diagnostics: 2 marker(s), including `~^ ERROR cannot find trait `Temp` in this scope [E0405]`, `~| ERROR associated type `Item` not found for `M` [E0220]`.

