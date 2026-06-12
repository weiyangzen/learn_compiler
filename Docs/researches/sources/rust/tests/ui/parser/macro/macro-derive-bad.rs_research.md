# Research: sources/rust/tests/ui/parser/macro/macro-derive-bad.rs

## Purpose
`macro-derive-bad.rs` is a macro parser and expansion boundary fixture. It exercises macro invocation, macro_rules! definition parsing, fragment matching, delimiter handling, or macro-position recovery. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/macro/macro-derive-bad.rs`.

## Important APIs/Data Structures
- Macro definitions: derive_incomplete_1, derive_incomplete_2, derive_incomplete_3, derive_incomplete_4, derive_noparens_1, derive_noparens_2, derive_noparens_3, derive_args_1...
- Attributes/crate directives: #![crate_type = "lib"]; #![feature(macro_derive)]
- Uses fat-arrow tokens, relevant to macro rules or match arms.

## Control Flow
- The crate is parsed as a library-style test, so top-level items are the primary flow.
- Macro definitions are parsed early; malformed matchers or transcribers should emit diagnostics without derailing later rules.
- Inline `//~` annotations mark 20 expected diagnostic anchor(s) along that parse path.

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
- Inline expected diagnostics: 20 annotation(s) covering error, note.
