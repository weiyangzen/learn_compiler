# Research: sources/rust/tests/ui/parser/recover/recover-pat-issues.rs

## Purpose
`recover-pat-issues.rs` is a parser recovery fixture. It exercises diagnostic recovery after malformed syntax so later tokens still produce useful parse structure and messages. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/recover/recover-pat-issues.rs`.

## Important APIs/Data Structures
- Function items: foo, bar, baz, qux, main
- Struct declarations or struct-like syntax: Foo, Bar, Magic
- Const items/usages: MAGIC
- Uses fat-arrow tokens, relevant to macro rules or match arms.
- Uses path separator `::`, relevant to path/keyword disambiguation.

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Match parsing checks arm heads, `=>` arrows, separators, and expression bodies.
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
- Recovery tests are sensitive to cascaded errors: a small token-consumption change may add, remove, or reorder diagnostics.

## Test/Build Signals
- No explicit compiletest directive is visible; default UI compile behavior applies.
- Inline expected diagnostics: 6 annotation(s) covering error.
