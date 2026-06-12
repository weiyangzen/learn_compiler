# Research: sources/rust/tests/ui/parser/raw/raw-literal-keywords.rs

## Purpose
`raw-literal-keywords.rs` is a raw identifier or raw literal parser fixture. It exercises lexing and parsing of raw identifiers, raw strings, raw byte strings, and malformed raw literal delimiters. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/raw/raw-literal-keywords.rs`.

## Important APIs/Data Structures
- Function items: test_if, test_struct, test_union, test_if_2, test_struct_2, test_union_2, main
- Struct declarations or struct-like syntax: Test

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Expression parsing includes control-flow heads/bodies and any intentionally malformed condition or block boundary.
- Item parsing walks declarations and nested bodies, where missing separators or misplaced clauses are expected to recover.
- Inline `//~` annotations mark 6 expected diagnostic anchor(s) along that parse path.

## Dependencies
- No nonstandard dependencies are visible; the source is a standalone compiletest parser fixture.

## Integration Points
- Lives under `tests/ui/parser`, so it integrates with Rust's compiletest UI suite for parser diagnostics.
- The source file is the test input; sibling `.stderr` and `.fixed` files, when present, define expected output and rustfix behavior.
- Inline annotations tie diagnostics to exact source lines and are consumed by the UI test harness.

## Risks
- Diagnostic wording and span placement are part of the test contract; parser changes can require stderr or annotation updates.
- Keyword tests are sensitive to edition and reserved-word category changes.
- Raw literal tests are sensitive to lexer delimiter accounting and EOF handling.

## Test/Build Signals
- No explicit compiletest directive is visible; default UI compile behavior applies.
- Inline expected diagnostics: 6 annotation(s) covering error.
