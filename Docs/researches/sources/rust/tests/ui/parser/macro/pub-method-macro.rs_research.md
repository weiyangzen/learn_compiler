# Research: sources/rust/tests/ui/parser/macro/pub-method-macro.rs

## Purpose
`pub-method-macro.rs` is a macro parser and expansion boundary fixture. It exercises macro invocation, macro_rules! definition parsing, fragment matching, delimiter handling, or macro-position recovery. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/macro/pub-method-macro.rs`.

## Important APIs/Data Structures
- Macro definitions: defn
- Function items: main
- Struct declarations or struct-like syntax: S
- `impl` occurrences: 1
- Module declarations: bleh
- Attributes/crate directives: 
    #[derive(Copy, Clone)]
- Uses fat-arrow tokens, relevant to macro rules or match arms.
- Contains lifetime/label-looking tokens that exercise apostrophe parsing.

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Macro definitions are parsed early; malformed matchers or transcribers should emit diagnostics without derailing later rules.
- Item parsing walks declarations and nested bodies, where missing separators or misplaced clauses are expected to recover.
- Inline `//~` annotations mark 3 expected diagnostic anchor(s) along that parse path.

## Dependencies
- May trigger module-file lookup or inline module parsing depending on the module form.
- Depends on built-in `macro_rules!` parsing before later expansion/recovery phases.

## Integration Points
- Lives under `tests/ui/parser`, so it integrates with Rust's compiletest UI suite for parser diagnostics.
- The source file is the test input; sibling `.stderr` and `.fixed` files, when present, define expected output and rustfix behavior.
- Inline annotations tie diagnostics to exact source lines and are consumed by the UI test harness.
- Macro parsing integration covers token-tree collection before or during parser recovery.
- Module-loading integration may involve source file resolution in addition to syntax parsing.

## Risks
- Diagnostic wording and span placement are part of the test contract; parser changes can require stderr or annotation updates.
- Macro parser fixtures can be affected by both parser changes and macro-fragment validation changes.

## Test/Build Signals
- No explicit compiletest directive is visible; default UI compile behavior applies.
- Inline expected diagnostics: 3 annotation(s) covering error, help.
