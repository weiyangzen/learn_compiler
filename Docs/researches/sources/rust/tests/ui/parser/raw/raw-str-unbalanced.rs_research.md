# Research: sources/rust/tests/ui/parser/raw/raw-str-unbalanced.rs

## Purpose
`raw-str-unbalanced.rs` is a raw identifier or raw literal parser fixture. It exercises lexing and parsing of raw identifiers, raw strings, raw byte strings, and malformed raw literal delimiters. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/raw/raw-str-unbalanced.rs`.

## Important APIs/Data Structures
- Function items: test, test2, main
- Const items/usages: A, B
- Static items/usages: s, str, s2
- Attributes/crate directives: #[test]
- Contains lifetime/label-looking tokens that exercise apostrophe parsing.

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Inline `//~` annotations mark 4 expected diagnostic anchor(s) along that parse path.

## Dependencies
- No nonstandard dependencies are visible; the source is a standalone compiletest parser fixture.

## Integration Points
- Lives under `tests/ui/parser`, so it integrates with Rust's compiletest UI suite for parser diagnostics.
- The source file is the test input; sibling `.stderr` and `.fixed` files, when present, define expected output and rustfix behavior.
- Inline annotations tie diagnostics to exact source lines and are consumed by the UI test harness.

## Risks
- Diagnostic wording and span placement are part of the test contract; parser changes can require stderr or annotation updates.
- Raw literal tests are sensitive to lexer delimiter accounting and EOF handling.

## Test/Build Signals
- No explicit compiletest directive is visible; default UI compile behavior applies.
- Inline expected diagnostics: 4 annotation(s) covering error.
