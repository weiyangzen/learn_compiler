# Research: sources/rust/tests/ui/parser/keyword-try-as-identifier-edition2018.rs

## Purpose
`keyword-try-as-identifier-edition2018.rs` is a keyword grammar fixture. It exercises reserved, strict, weak, or edition-specific keyword handling in positions where identifiers or bounds are parsed. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/keyword-try-as-identifier-edition2018.rs`.

## Important APIs/Data Structures
- Function items: main

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Inline `//~` annotations mark 1 expected diagnostic anchor(s) along that parse path.

## Dependencies
- No nonstandard dependencies are visible; the source is a standalone compiletest parser fixture.

## Integration Points
- Lives under `tests/ui/parser`, so it integrates with Rust's compiletest UI suite for parser diagnostics.
- The source file is the test input; sibling `.stderr` and `.fixed` files, when present, define expected output and rustfix behavior.
- Inline annotations tie diagnostics to exact source lines and are consumed by the UI test harness.
- Header directives adjust compiletest mode, edition, revisions, flags, or auxiliary crates for this specific fixture.

## Risks
- Diagnostic wording and span placement are part of the test contract; parser changes can require stderr or annotation updates.
- Keyword tests are sensitive to edition and reserved-word category changes.

## Test/Build Signals
- Compiletest directives: //@ edition: 2018
- Inline expected diagnostics: 1 annotation(s) covering error.
