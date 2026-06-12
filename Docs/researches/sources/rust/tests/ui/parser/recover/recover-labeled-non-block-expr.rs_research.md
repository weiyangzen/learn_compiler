# Research: sources/rust/tests/ui/parser/recover/recover-labeled-non-block-expr.rs

## Purpose
`recover-labeled-non-block-expr.rs` is a parser recovery fixture. It exercises diagnostic recovery after malformed syntax so later tokens still produce useful parse structure and messages. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/recover/recover-labeled-non-block-expr.rs`.

## Important APIs/Data Structures
- Function items: main
- Attributes/crate directives:     #[allow(unused_labels)]
- Uses fat-arrow tokens, relevant to macro rules or match arms.
- Contains lifetime/label-looking tokens that exercise apostrophe parsing.

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Match parsing checks arm heads, `=>` arrows, separators, and expression bodies.
- Expression parsing includes control-flow heads/bodies and any intentionally malformed condition or block boundary.
- Inline `//~` annotations mark 6 expected diagnostic anchor(s) along that parse path.

## Dependencies
- No nonstandard dependencies are visible; the source is a standalone compiletest parser fixture.

## Integration Points
- Lives under `tests/ui/parser`, so it integrates with Rust's compiletest UI suite for parser diagnostics.
- The source file is the test input; sibling `.stderr` and `.fixed` files, when present, define expected output and rustfix behavior.
- Inline annotations tie diagnostics to exact source lines and are consumed by the UI test harness.
- Header directives adjust compiletest mode, edition, revisions, flags, or auxiliary crates for this specific fixture.

## Risks
- Diagnostic wording and span placement are part of the test contract; parser changes can require stderr or annotation updates.
- Recovery tests are sensitive to cascaded errors: a small token-consumption change may add, remove, or reorder diagnostics.

## Test/Build Signals
- Compiletest directives: //@ run-rustfix
- Inline expected diagnostics: 6 annotation(s) covering error.
