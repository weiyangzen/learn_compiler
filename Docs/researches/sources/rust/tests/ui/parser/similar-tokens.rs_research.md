# Research: sources/rust/tests/ui/parser/similar-tokens.rs

## Purpose
`similar-tokens.rs` is a parser UI fixture. It exercises front-end parsing behavior for the construct encoded in the filename and inline expectations. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/similar-tokens.rs`.

## Important APIs/Data Structures
- Function items: main
- Struct declarations or struct-like syntax: A, B
- Module declarations: x
- Use paths: x::{A. B}
- Attributes/crate directives: #![allow(unused_imports)]
- Uses path separator `::`, relevant to path/keyword disambiguation.

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Item parsing walks declarations and nested bodies, where missing separators or misplaced clauses are expected to recover.
- Inline `//~` annotations mark 1 expected diagnostic anchor(s) along that parse path.

## Dependencies
- May trigger module-file lookup or inline module parsing depending on the module form.

## Integration Points
- Lives under `tests/ui/parser`, so it integrates with Rust's compiletest UI suite for parser diagnostics.
- The source file is the test input; sibling `.stderr` and `.fixed` files, when present, define expected output and rustfix behavior.
- Inline annotations tie diagnostics to exact source lines and are consumed by the UI test harness.
- Module-loading integration may involve source file resolution in addition to syntax parsing.

## Risks
- Diagnostic wording and span placement are part of the test contract; parser changes can require stderr or annotation updates.

## Test/Build Signals
- No explicit compiletest directive is visible; default UI compile behavior applies.
- Inline expected diagnostics: 1 annotation(s) covering error.
