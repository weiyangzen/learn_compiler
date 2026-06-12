# Research: sources/rust/tests/ui/parser/label-is-actually-char.rs

## Purpose
`label-is-actually-char.rs` is a lifetime and label parser fixture. It exercises disambiguation among lifetimes, labels, character literals, and label-like expression starts. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/label-is-actually-char.rs`.

## Important APIs/Data Structures
- Function items: main, f, g, h
- Uses fat-arrow tokens, relevant to macro rules or match arms.
- Contains lifetime/label-looking tokens that exercise apostrophe parsing.

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Match parsing checks arm heads, `=>` arrows, separators, and expression bodies.
- Expression parsing includes control-flow heads/bodies and any intentionally malformed condition or block boundary.
- Inline `//~` annotations mark 16 expected diagnostic anchor(s) along that parse path.

## Dependencies
- No nonstandard dependencies are visible; the source is a standalone compiletest parser fixture.

## Integration Points
- Lives under `tests/ui/parser`, so it integrates with Rust's compiletest UI suite for parser diagnostics.
- The source file is the test input; sibling `.stderr` and `.fixed` files, when present, define expected output and rustfix behavior.
- Inline annotations tie diagnostics to exact source lines and are consumed by the UI test harness.

## Risks
- Diagnostic wording and span placement are part of the test contract; parser changes can require stderr or annotation updates.

## Test/Build Signals
- No explicit compiletest directive is visible; default UI compile behavior applies.
- Inline expected diagnostics: 16 annotation(s) covering error, help.
