# Research: sources/rust/tests/ui/parser/missing-expression-in-for-loop.rs

## Purpose
`missing-expression-in-for-loop.rs` is a missing-token parser fixture. It exercises diagnostics and suggestions when required keywords, separators, expressions, or closing tokens are omitted. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/missing-expression-in-for-loop.rs`.

## Important APIs/Data Structures
- Function items: main

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Expression parsing includes control-flow heads/bodies and any intentionally malformed condition or block boundary.
- Inline `//~` annotations mark 1 expected diagnostic anchor(s) along that parse path.

## Dependencies
- No nonstandard dependencies are visible; the source is a standalone compiletest parser fixture.

## Integration Points
- Lives under `tests/ui/parser`, so it integrates with Rust's compiletest UI suite for parser diagnostics.
- The source file is the test input; sibling `.stderr` and `.fixed` files, when present, define expected output and rustfix behavior.
- Inline annotations tie diagnostics to exact source lines and are consumed by the UI test harness.

## Risks
- Diagnostic wording and span placement are part of the test contract; parser changes can require stderr or annotation updates.
- Recovery tests are sensitive to cascaded errors: a small token-consumption change may add, remove, or reorder diagnostics.

## Test/Build Signals
- No explicit compiletest directive is visible; default UI compile behavior applies.
- Inline expected diagnostics: 1 annotation(s) covering error.
