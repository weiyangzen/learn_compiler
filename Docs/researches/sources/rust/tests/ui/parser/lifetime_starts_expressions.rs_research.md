# Research: sources/rust/tests/ui/parser/lifetime_starts_expressions.rs

## Purpose
`lifetime_starts_expressions.rs` is a lifetime and label parser fixture. It exercises disambiguation among lifetimes, labels, character literals, and label-like expression starts. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/lifetime_starts_expressions.rs`.

## Important APIs/Data Structures
- Function items: foo, bar, baz, main
- Attributes/crate directives: #![allow(unused, dead_code)]
- Contains lifetime/label-looking tokens that exercise apostrophe parsing.

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Expression parsing includes control-flow heads/bodies and any intentionally malformed condition or block boundary.
- Inline `//~` annotations mark 6 expected diagnostic anchor(s) along that parse path.

## Dependencies
- No nonstandard dependencies are visible; the source is a standalone compiletest parser fixture.

## Integration Points
- Lives under `tests/ui/parser`, so it integrates with Rust's compiletest UI suite for parser diagnostics.
- The source file is the test input; sibling `.stderr` and `.fixed` files, when present, define expected output and rustfix behavior.
- Inline annotations tie diagnostics to exact source lines and are consumed by the UI test harness.

## Risks
- Diagnostic wording and span placement are part of the test contract; parser changes can require stderr or annotation updates.

## Test/Build Signals
- No explicit compiletest directive is visible; default UI compile behavior applies.
- Inline expected diagnostics: 6 annotation(s) covering error, warning, help.
