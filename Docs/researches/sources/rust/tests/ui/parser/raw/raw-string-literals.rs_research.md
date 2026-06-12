# Research: sources/rust/tests/ui/parser/raw/raw-string-literals.rs

## Purpose
`raw-string-literals.rs` is a raw identifier or raw literal parser fixture. It exercises lexing and parsing of raw identifiers, raw strings, raw byte strings, and malformed raw literal delimiters. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/raw/raw-string-literals.rs`.

## Important APIs/Data Structures
- Function items: main

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Expression parsing includes control-flow heads/bodies and any intentionally malformed condition or block boundary.
- No inline diagnostic anchors are present; pass/fail behavior is inferred from compiletest directives and filename.

## Dependencies
- No nonstandard dependencies are visible; the source is a standalone compiletest parser fixture.

## Integration Points
- Lives under `tests/ui/parser`, so it integrates with Rust's compiletest UI suite for parser diagnostics.
- The source file is the test input; sibling `.stderr` and `.fixed` files, when present, define expected output and rustfix behavior.
- Header directives adjust compiletest mode, edition, revisions, flags, or auxiliary crates for this specific fixture.

## Risks
- Because this fixture has few or no inline errors, its intent can be easy to weaken accidentally during parser refactors.
- Raw literal tests are sensitive to lexer delimiter accounting and EOF handling.

## Test/Build Signals
- Compiletest directives: //@ run-pass; // ignore-tidy-tab: Raw strings deliberately contain tabs; // ignore-tidy-linelength: Long pattern string for vim syntax test
- No `//~` inline diagnostic annotations were found.
- The directives indicate the fixture is expected to pass at the requested compile stage.
