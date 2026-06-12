# Research: sources/rust/tests/ui/parser/mod_file_not_exist_windows.rs

## Purpose
`mod_file_not_exist_windows.rs` is a parser UI fixture. It exercises front-end parsing behavior for the construct encoded in the filename and inline expectations. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/mod_file_not_exist_windows.rs`.

## Important APIs/Data Structures
- Function items: main
- Module declarations: not_a_real_file
- Uses path separator `::`, relevant to path/keyword disambiguation.

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Expression parsing includes control-flow heads/bodies and any intentionally malformed condition or block boundary.
- Inline `//~` annotations mark 4 expected diagnostic anchor(s) along that parse path.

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

## Test/Build Signals
- Compiletest directives: //@ only-windows
- Inline expected diagnostics: 4 annotation(s) covering error, help.
