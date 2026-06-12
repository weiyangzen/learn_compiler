# Research: sources/rust/tests/ui/parser/qualified-path-in-turbofish.rs

## Purpose
`qualified-path-in-turbofish.rs` is a parser UI fixture. It exercises front-end parsing behavior for the construct encoded in the filename and inline expectations. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/qualified-path-in-turbofish.rs`.

## Important APIs/Data Structures
- Function items: template, main
- Struct declarations or struct-like syntax: Impl
- Trait declarations or trait-like syntax: T
- `impl` occurrences: 1
- Type aliases or type-keyword positions: Ty
- Uses path separator `::`, relevant to path/keyword disambiguation.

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
- Header directives adjust compiletest mode, edition, revisions, flags, or auxiliary crates for this specific fixture.

## Risks
- Diagnostic wording and span placement are part of the test contract; parser changes can require stderr or annotation updates.

## Test/Build Signals
- Compiletest directives: //@ run-rustfix
- Inline expected diagnostics: 1 annotation(s) covering error.
