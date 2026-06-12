# Research: sources/rust/tests/ui/parser/macro/unicode-control-codepoints-macros.rs

## Purpose
`unicode-control-codepoints-macros.rs` is a macro parser and expansion boundary fixture. It exercises macro invocation, macro_rules! definition parsing, fragment matching, delimiter handling, or macro-position recovery. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/macro/unicode-control-codepoints-macros.rs`.

## Important APIs/Data Structures
- Macro definitions: foo, empty
- Function items: main
- Module declarations: a, b
- Use paths: unicode_control::*
- Uses fat-arrow tokens, relevant to macro rules or match arms.
- Uses path separator `::`, relevant to path/keyword disambiguation.

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Macro definitions are parsed early; malformed matchers or transcribers should emit diagnostics without derailing later rules.
- Expression parsing includes control-flow heads/bodies and any intentionally malformed condition or block boundary.
- Inline `//~` annotations mark 5 expected diagnostic anchor(s) along that parse path.

## Dependencies
- External crates declared: unicode_control
- May trigger module-file lookup or inline module parsing depending on the module form.
- Depends on built-in `macro_rules!` parsing before later expansion/recovery phases.

## Integration Points
- Lives under `tests/ui/parser`, so it integrates with Rust's compiletest UI suite for parser diagnostics.
- The source file is the test input; sibling `.stderr` and `.fixed` files, when present, define expected output and rustfix behavior.
- Inline annotations tie diagnostics to exact source lines and are consumed by the UI test harness.
- Header directives adjust compiletest mode, edition, revisions, flags, or auxiliary crates for this specific fixture.
- Macro parsing integration covers token-tree collection before or during parser recovery.
- Module-loading integration may involve source file resolution in addition to syntax parsing.

## Risks
- Diagnostic wording and span placement are part of the test contract; parser changes can require stderr or annotation updates.
- Macro parser fixtures can be affected by both parser changes and macro-fragment validation changes.

## Test/Build Signals
- Compiletest directives: //@ edition: 2021; //@ proc-macro: unicode-control.rs; //@ ignore-backends: gcc
- Inline expected diagnostics: 5 annotation(s) covering error.
