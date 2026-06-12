# Research: sources/rust/tests/ui/parser/issues/misplaced-return-type-complex-type-issue-126311.rs

## Purpose
`misplaced-return-type-complex-type-issue-126311.rs` is a regression fixture for a parser issue. It exercises specific parser diagnostic or recovery behavior tied to the issue named in the filename. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/issues/misplaced-return-type-complex-type-issue-126311.rs`.

## Important APIs/Data Structures
- Function items: foo, main
- `impl` occurrences: 1
- Type aliases or type-keyword positions: should, after
- Contains lifetime/label-looking tokens that exercise apostrophe parsing.

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Item parsing walks declarations and nested bodies, where missing separators or misplaced clauses are expected to recover.
- Inline `//~` annotations mark 2 expected diagnostic anchor(s) along that parse path.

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
- Inline expected diagnostics: 2 annotation(s) covering error, help.
