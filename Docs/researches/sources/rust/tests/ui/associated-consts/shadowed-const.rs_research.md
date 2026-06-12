# Research: sources/rust/tests/ui/associated-consts/shadowed-const.rs
## Purpose
This file is a associated constants UI test named `shadowed const`. It exercises diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `Checking that none of these ICE, which was introduced in`; `https://github.com/rust-lang/rust/issues/93553`.

## Important APIs/Data Structures
- Traits: `Foo`, `Baz`, `Baz2`, `Baz3`.
- Functions: `foo`, `main`.
- Associated/type aliases: `Bar`.
- Constants: `Bar`, `Bar`, `BAR`, `QUX`.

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
- Expected inline diagnostics: 1 marker(s), including `~^ ERROR expected type, found constant`.

