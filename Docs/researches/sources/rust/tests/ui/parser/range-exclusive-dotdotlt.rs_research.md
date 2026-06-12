# Research: sources/rust/tests/ui/parser/range-exclusive-dotdotlt.rs

## Purpose
`range-exclusive-dotdotlt.rs` is a pattern or range grammar fixture. It exercises pattern grammar, range syntax, tuple patterns, references, and ambiguity recovery. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/range-exclusive-dotdotlt.rs`.

## Important APIs/Data Structures
- Function items: foo, bar, baz, qux, quux, foobar, ok1, ok2, main
- Uses path separator `::`, relevant to path/keyword disambiguation.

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
- Inline expected diagnostics: 10 annotation(s) covering error, help.
