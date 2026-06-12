# Research: sources/rust/tests/ui/parser/item-free-type-bounds-semantic-fail.rs

## Purpose
`item-free-type-bounds-semantic-fail.rs` is a parser UI fixture. It exercises front-end parsing behavior for the construct encoded in the filename and inline expectations. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/item-free-type-bounds-semantic-fail.rs`.

## Important APIs/Data Structures
- Function items: main, semantics
- Type aliases or type-keyword positions: A, alias, B, C, D, E, parameter, F
- Contains lifetime/label-looking tokens that exercise apostrophe parsing.

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Inline `//~` annotations mark 10 expected diagnostic anchor(s) along that parse path.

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
- Inline expected diagnostics: 10 annotation(s) covering error.
