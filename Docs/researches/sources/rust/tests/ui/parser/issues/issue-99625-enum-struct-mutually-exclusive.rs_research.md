# Research: sources/rust/tests/ui/parser/issues/issue-99625-enum-struct-mutually-exclusive.rs

## Purpose
`issue-99625-enum-struct-mutually-exclusive.rs` is a regression fixture for a parser issue. It exercises specific parser diagnostic or recovery behavior tied to the issue named in the filename. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/issues/issue-99625-enum-struct-mutually-exclusive.rs`.

## Important APIs/Data Structures
- Function items: main
- Struct declarations or struct-like syntax: Range
- Enum declarations or enum-like syntax: struct

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Item parsing walks declarations and nested bodies, where missing separators or misplaced clauses are expected to recover.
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

## Test/Build Signals
- Compiletest directives: //@ run-rustfix
- Inline expected diagnostics: 1 annotation(s) covering error.
