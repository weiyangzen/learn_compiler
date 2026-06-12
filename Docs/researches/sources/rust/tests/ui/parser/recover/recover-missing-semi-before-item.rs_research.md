# Research: sources/rust/tests/ui/parser/recover/recover-missing-semi-before-item.rs

## Purpose
`recover-missing-semi-before-item.rs` is a parser recovery fixture. It exercises diagnostic recovery after malformed syntax so later tokens still produce useful parse structure and messages. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/recover/recover-missing-semi-before-item.rs`.

## Important APIs/Data Structures
- Function items: for_struct, for_union, for_enum, for_fn, foo, for_extern, for_impl, for_use, for_mod, for_type...
- Struct declarations or struct-like syntax: Foo, Bar
- Enum declarations or enum-like syntax: Foo
- `impl` occurrences: 2
- Module declarations: foo, bar
- Const items/usages: X
- Type aliases or type-keyword positions: Foo
- Use paths: bar::Bar
- Attributes/crate directives: 
#![allow(unused_variables, dead_code, unused_imports)]
- Uses path separator `::`, relevant to path/keyword disambiguation.

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Item parsing walks declarations and nested bodies, where missing separators or misplaced clauses are expected to recover.
- Inline `//~` annotations mark 10 expected diagnostic anchor(s) along that parse path.

## Dependencies
- May trigger module-file lookup or inline module parsing depending on the module form.

## Integration Points
- Lives under `tests/ui/parser`, so it integrates with Rust's compiletest UI suite for parser diagnostics.
- The source file is the test input; sibling `.stderr` and `.fixed` files, when present, define expected output and rustfix behavior.
- Inline annotations tie diagnostics to exact source lines and are consumed by the UI test harness.
- Header directives adjust compiletest mode, edition, revisions, flags, or auxiliary crates for this specific fixture.
- Module-loading integration may involve source file resolution in addition to syntax parsing.

## Risks
- Diagnostic wording and span placement are part of the test contract; parser changes can require stderr or annotation updates.
- Recovery tests are sensitive to cascaded errors: a small token-consumption change may add, remove, or reorder diagnostics.

## Test/Build Signals
- Compiletest directives: //@ run-rustfix
- Inline expected diagnostics: 10 annotation(s) covering error.
