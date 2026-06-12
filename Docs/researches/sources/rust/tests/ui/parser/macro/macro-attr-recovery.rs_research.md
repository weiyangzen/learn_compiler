# Research: sources/rust/tests/ui/parser/macro/macro-attr-recovery.rs

## Purpose
`macro-attr-recovery.rs` is a macro parser and expansion boundary fixture. It exercises macro invocation, macro_rules! definition parsing, fragment matching, delimiter handling, or macro-position recovery. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/macro/macro-attr-recovery.rs`.

## Important APIs/Data Structures
- Macro definitions: attr
- Struct declarations or struct-like syntax: S
- Attributes/crate directives: #![crate_type = "lib"]; #![feature(macro_attr)]; 
#[attr]
- Uses fat-arrow tokens, relevant to macro rules or match arms.

## Control Flow
- The crate is parsed as a library-style test, so top-level items are the primary flow.
- Macro definitions are parsed early; malformed matchers or transcribers should emit diagnostics without derailing later rules.
- Item parsing walks declarations and nested bodies, where missing separators or misplaced clauses are expected to recover.
- Inline `//~` annotations mark 2 expected diagnostic anchor(s) along that parse path.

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
- Recovery tests are sensitive to cascaded errors: a small token-consumption change may add, remove, or reorder diagnostics.
- Macro parser fixtures can be affected by both parser changes and macro-fragment validation changes.

## Test/Build Signals
- No explicit compiletest directive is visible; default UI compile behavior applies.
- Inline expected diagnostics: 2 annotation(s) covering error.
