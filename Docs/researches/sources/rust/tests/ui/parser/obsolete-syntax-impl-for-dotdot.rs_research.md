# Research: sources/rust/tests/ui/parser/obsolete-syntax-impl-for-dotdot.rs

## Purpose
`obsolete-syntax-impl-for-dotdot.rs` is a removed syntax rejection fixture. It exercises diagnostics for obsolete Rust syntax forms and recovery into modern parser expectations. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/obsolete-syntax-impl-for-dotdot.rs`.

## Important APIs/Data Structures
- Function items: main
- Trait declarations or trait-like syntax: Trait1, Trait2
- `impl` occurrences: 3
- Attributes/crate directives: 
#[cfg(not_enabled)]

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Expression parsing includes control-flow heads/bodies and any intentionally malformed condition or block boundary.
- Item parsing walks declarations and nested bodies, where missing separators or misplaced clauses are expected to recover.
- Inline `//~` annotations mark 1 expected diagnostic anchor(s) along that parse path.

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
- Inline expected diagnostics: 1 annotation(s) covering error.
