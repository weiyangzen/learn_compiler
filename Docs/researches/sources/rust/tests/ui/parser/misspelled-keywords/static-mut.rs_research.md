# Research: sources/rust/tests/ui/parser/misspelled-keywords/static-mut.rs

## Purpose
`static-mut.rs` is a keyword spelling and suggestion fixture. It exercises keyword typo recognition and recovery suggestions for common misspellings or long-form alternatives. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/misspelled-keywords/static-mut.rs`.

## Important APIs/Data Structures
- Function items: main
- Static items/usages: muta
- Type aliases or type-keyword positions: for

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Expression parsing includes control-flow heads/bodies and any intentionally malformed condition or block boundary.
- Inline `//~` annotations mark 2 expected diagnostic anchor(s) along that parse path.

## Dependencies
- No nonstandard dependencies are visible; the source is a standalone compiletest parser fixture.

## Integration Points
- Lives under `tests/ui/parser`, so it integrates with Rust's compiletest UI suite for parser diagnostics.
- The source file is the test input; sibling `.stderr` and `.fixed` files, when present, define expected output and rustfix behavior.
- Inline annotations tie diagnostics to exact source lines and are consumed by the UI test harness.

## Risks
- Diagnostic wording and span placement are part of the test contract; parser changes can require stderr or annotation updates.
- Keyword tests are sensitive to edition and reserved-word category changes.

## Test/Build Signals
- No explicit compiletest directive is visible; default UI compile behavior applies.
- Inline expected diagnostics: 2 annotation(s) covering error.
