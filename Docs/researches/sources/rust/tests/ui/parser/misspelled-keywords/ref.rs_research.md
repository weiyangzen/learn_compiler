# Research: sources/rust/tests/ui/parser/misspelled-keywords/ref.rs

## Purpose
`ref.rs` is a keyword spelling and suggestion fixture. It exercises keyword typo recognition and recovery suggestions for common misspellings or long-form alternatives. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/misspelled-keywords/ref.rs`.

## Important APIs/Data Structures
- Function items: main
- Uses fat-arrow tokens, relevant to macro rules or match arms.

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Match parsing checks arm heads, `=>` arrows, separators, and expression bodies.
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
