# Research: sources/rust/tests/ui/associated-types/associated-type-projection-ambig-between-bound-and-where-clause.rs
## Purpose
This file is a associated types UI test named `associated type projection ambig between bound and where clause`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Test equality constraints in a where clause where the type being`; `equated appears in a supertrait.`.

## Important APIs/Data Structures
- Traits: `Vehicle`, `Box`, `E`.
- ADTs: `D`.
- Implementations/projections: `impl D<X> where X : Vehicle`.
- Functions: `go`, `mail`, `a`, `b`, `c`, `d`, `e`, `f`, `main`.
- Associated/type aliases: `being`, `Color`, `Color`.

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
- Expected inline diagnostics: 6 marker(s), including `~^ ERROR ambiguous associated type `Color` in bounds of `C``, `~^ ERROR ambiguous associated type `Color` in bounds of `C``, `~^ ERROR ambiguous associated type `Color` in bounds of `C``, `~^ ERROR ambiguous associated type `Color` in bounds of `X``, `~^ ERROR ambiguous associated type `Color` in bounds of `X``, `~^ ERROR ambiguous associated type `Color` in bounds of `X``.

