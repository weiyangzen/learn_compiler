# Research: sources/rust/tests/ui/associated-consts/issue-24949-assoc-const-static-recursion-trait-default.rs
## Purpose
This file is a associated constants UI test named `issue 24949 assoc const static recursion trait default`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Check for recursion involving references to trait-associated const default.`.

## Important APIs/Data Structures
- Traits: `Foo`, `FooDefault`.
- ADTs: `GlobalDefaultRef`.
- Implementations/projections: `impl FooDefault for GlobalDefaultRef`.
- Functions: `main`.
- Constants: `default`, `BAR`, `BAR`, `DEFAULT_REF_BAR`.

## Control Flow
- `main` is the crate entry point and drives the test by instantiating the relevant types, calling trait methods, or forcing type checking.
- `impl` blocks connect concrete types to traits or inherent associated items, creating lookup and projection paths.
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
- Expected inline diagnostics: 1 marker(s), including `~ ERROR E0391`.

