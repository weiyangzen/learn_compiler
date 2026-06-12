# Research: sources/rust/tests/ui/parser/match-arm-without-braces.rs

## Purpose
`match-arm-without-braces.rs` is a match expression parser fixture. It exercises match arm separator, body, arrow, and recovery behavior. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/match-arm-without-braces.rs`.

## Important APIs/Data Structures
- Function items: get, default, main
- Struct declarations or struct-like syntax: S
- Enum declarations or enum-like syntax: Val
- `impl` occurrences: 2
- Uses fat-arrow tokens, relevant to macro rules or match arms.
- Uses path separator `::`, relevant to path/keyword disambiguation.

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Match parsing checks arm heads, `=>` arrows, separators, and expression bodies.
- Expression parsing includes control-flow heads/bodies and any intentionally malformed condition or block boundary.
- Item parsing walks declarations and nested bodies, where missing separators or misplaced clauses are expected to recover.
- Inline `//~` annotations mark 11 expected diagnostic anchor(s) along that parse path.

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
- Inline expected diagnostics: 11 annotation(s) covering error.
