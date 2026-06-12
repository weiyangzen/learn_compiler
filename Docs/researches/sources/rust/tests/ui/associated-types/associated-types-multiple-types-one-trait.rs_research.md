# Research: sources/rust/tests/ui/associated-types/associated-types-multiple-types-one-trait.rs
## Purpose
This file is a associated types UI test named `associated types multiple types one trait`. It exercises diagnostic output using a compact Rust test case rather than production library code.

## Important APIs/Data Structures
- Traits: `Foo`.
- Functions: `have_x_want_x`, `have_x_want_y`, `have_y_want_x`, `have_y_want_y`, `have_xy_want_x`, `have_xy_want_y`, `have_xy_want_xy`, `want_x`, `want_y`, `main`.
- Associated/type aliases: `X`, `Y`, `mismatch`, `mismatch`.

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
- Expected inline diagnostics: 2 marker(s), including `~ ERROR type mismatch`, `~ ERROR type mismatch`.

