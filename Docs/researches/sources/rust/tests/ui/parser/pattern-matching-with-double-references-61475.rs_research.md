# Research: sources/rust/tests/ui/parser/pattern-matching-with-double-references-61475.rs

## Purpose
`pattern-matching-with-double-references-61475.rs` is a match expression parser fixture. It exercises match arm separator, body, arrow, and recovery behavior. The file is intentionally small so compiletest can pin the parser behavior represented by `sources/rust/tests/ui/parser/pattern-matching-with-double-references-61475.rs`.

## Important APIs/Data Structures
- Function items: main
- Enum declarations or enum-like syntax: E
- Attributes/crate directives: #![allow(dead_code)]
- Uses fat-arrow tokens, relevant to macro rules or match arms.
- Uses path separator `::`, relevant to path/keyword disambiguation.

## Control Flow
- The parser enters through `fn main` when the crate is parsed as a binary-style UI test.
- Match parsing checks arm heads, `=>` arrows, separators, and expression bodies.
- Item parsing walks declarations and nested bodies, where missing separators or misplaced clauses are expected to recover.
- No inline diagnostic anchors are present; pass/fail behavior is inferred from compiletest directives and filename.

## Dependencies
- No nonstandard dependencies are visible; the source is a standalone compiletest parser fixture.

## Integration Points
- Lives under `tests/ui/parser`, so it integrates with Rust's compiletest UI suite for parser diagnostics.
- The source file is the test input; sibling `.stderr` and `.fixed` files, when present, define expected output and rustfix behavior.
- Header directives adjust compiletest mode, edition, revisions, flags, or auxiliary crates for this specific fixture.

## Risks
- Because this fixture has few or no inline errors, its intent can be easy to weaken accidentally during parser refactors.

## Test/Build Signals
- Compiletest directives: //@ run-pass
- No `//~` inline diagnostic annotations were found.
- The directives indicate the fixture is expected to pass at the requested compile stage.
