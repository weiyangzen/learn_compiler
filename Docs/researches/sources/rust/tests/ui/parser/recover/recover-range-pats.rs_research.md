# Research: sources/rust/tests/ui/parser/recover/recover-range-pats.rs

## Purpose
`recover-range-pats.rs` is a macro parser and expansion boundary fixture. It exercises macro invocation, macro_rules! definition parsing, fragment matching, delimiter handling, or macro-position recovery. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/recover/recover-range-pats.rs`.

## Important APIs/Data Structures
- Macro definitions: mac2, mac
- Function items: main, exclusive_from_to, inclusive_from_to, inclusive2_from_to, exclusive_from, inclusive_from, inclusive2_from, exclusive_to, inclusive_to, inclusive2_to...
- Const items/usages: X, Y
- Attributes/crate directives: 
#![deny(ellipsis_inclusive_range_patterns)]
- Uses fat-arrow tokens, relevant to macro rules or match arms.
- Contains lifetime/label-looking tokens that exercise apostrophe parsing.

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Macro definitions are parsed early; malformed matchers or transcribers should emit diagnostics without derailing later rules.
- Expression parsing includes control-flow heads/bodies and any intentionally malformed condition or block boundary.
- Inline `//~` annotations mark 78 expected diagnostic anchor(s) along that parse path.

## Dependencies
- Depends on built-in `macro_rules!` parsing before later expansion/recovery phases.

## Integration Points
- Lives under `tests/ui/parser`, so it integrates with Rust's compiletest UI suite for parser diagnostics.
- The source file is the test input; sibling `.stderr` and `.fixed` files, when present, define expected output and rustfix behavior.
- Inline annotations tie diagnostics to exact source lines and are consumed by the UI test harness.
- Header directives adjust compiletest mode, edition, revisions, flags, or auxiliary crates for this specific fixture.
- Macro parsing integration covers token-tree collection before or during parser recovery.

## Risks
- Diagnostic wording and span placement are part of the test contract; parser changes can require stderr or annotation updates.
- Recovery tests are sensitive to cascaded errors: a small token-consumption change may add, remove, or reorder diagnostics.

## Test/Build Signals
- Compiletest directives: //@ edition:2015
- Inline expected diagnostics: 78 annotation(s) covering error.
