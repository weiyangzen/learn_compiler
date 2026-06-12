# Research: sources/rust/tests/ui/associated-type-bounds/issue-102335-ty.rs
## Purpose
This file is a associated type bounds UI test named `issue 102335 ty`. It exercises diagnostic output using a compact Rust test case rather than production library code.

## Important APIs/Data Structures
- Traits: `T`, `T2`, `Q`, `S`.
- Functions: `main`.
- Associated/type aliases: `A`, `A`, `C`.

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
- Expected inline diagnostics: 4 marker(s), including `~^ ERROR associated item constraints are not allowed here`, `~| ERROR associated item constraints are not allowed here`, `~^ ERROR associated item constraints are not allowed here`, `~| ERROR associated item constraints are not allowed here`.

