# Research: sources/rust/tests/ui/parser/macro/macro-attr-bad.rs

## Purpose
`macro-attr-bad.rs` is a macro parser and expansion boundary fixture. It exercises macro invocation, macro_rules! definition parsing, fragment matching, delimiter handling, or macro-position recovery. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/macro/macro-attr-bad.rs`.

## Important APIs/Data Structures
- Macro definitions: attr_incomplete_1, attr_incomplete_2, attr_incomplete_3, attr_incomplete_4, attr_incomplete_5, attr_incomplete_6, attr_noparens_1, attr_noparens_2...
- Attributes/crate directives: #![crate_type = "lib"]; #![feature(macro_attr)]
- Uses fat-arrow tokens, relevant to macro rules or match arms.

## Control Flow
- The crate is parsed as a library-style test, so top-level items are the primary flow.
- Macro definitions are parsed early; malformed matchers or transcribers should emit diagnostics without derailing later rules.
- Inline `//~` annotations mark 12 expected diagnostic anchor(s) along that parse path.

## Dependencies
- Crate-level `crate_type` attribute changes the test crate shape, usually to avoid requiring `main`.
- Depends on built-in `macro_rules!` parsing before later expansion/recovery phases.

## Integration Points
- Lives under `tests/ui/parser`, so it integrates with Rust's compiletest UI suite for parser diagnostics.
- The source file is the test input; sibling `.stderr` and `.fixed` files, when present, define expected output and rustfix behavior.
- Inline annotations tie diagnostics to exact source lines and are consumed by the UI test harness.
- Macro parsing integration covers token-tree collection before or during parser recovery.

## Risks
- Diagnostic wording and span placement are part of the test contract; parser changes can require stderr or annotation updates.
- Macro parser fixtures can be affected by both parser changes and macro-fragment validation changes.

## Test/Build Signals
- No explicit compiletest directive is visible; default UI compile behavior applies.
- Inline expected diagnostics: 12 annotation(s) covering error.
