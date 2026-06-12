# Research: sources/rust/tests/ui/associated-consts/associated-const-in-enum-discriminant.rs
## Purpose
This file is a associated constants UI test named `associated const in enum discriminant`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `! Regression test for <https://github.com/rust-lang/rust/issues/31910>`.

## Important APIs/Data Structures
- Traits: `Trait`.
- ADTs: `Enum`, `variant`.
- Functions: `main`.
- Associated/type aliases: `parameter`.
- Constants: `Number`.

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
- Expected inline diagnostics: 5 marker(s), including `~^ ERROR: `T` is never used`, `~| NOTE: unused type parameter`, `~^ ERROR: mismatched types`, `~| NOTE: expected `isize`, found `i32``, `~| NOTE: enum variant discriminant`.

