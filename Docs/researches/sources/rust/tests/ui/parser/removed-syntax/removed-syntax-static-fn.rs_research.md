# Research: sources/rust/tests/ui/parser/removed-syntax/removed-syntax-static-fn.rs

## Purpose
`removed-syntax-static-fn.rs` is a removed syntax rejection fixture. It exercises diagnostics for obsolete Rust syntax forms and recovery into modern parser expectations. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/removed-syntax/removed-syntax-static-fn.rs`.

## Important APIs/Data Structures
- Function items: f, main
- Struct declarations or struct-like syntax: S
- `impl` occurrences: 1
- Static items/usages: fn
- Type aliases or type-keyword positions: for

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Expression parsing includes control-flow heads/bodies and any intentionally malformed condition or block boundary.
- Item parsing walks declarations and nested bodies, where missing separators or misplaced clauses are expected to recover.
- Inline `//~` annotations mark 3 expected diagnostic anchor(s) along that parse path.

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
- Inline expected diagnostics: 3 annotation(s) covering error.
